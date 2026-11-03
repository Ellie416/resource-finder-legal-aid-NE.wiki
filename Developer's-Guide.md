<html>
<body>
<!--StartFragment--><html></p><h1>Legal Aid NE Resource Finder Developer's Guide</h1></div><h2>1. Purpose and Scope</h2><p>This guide is intended for the IT team responsible for configuring, deploying, and maintaining the Resource Finder.</p><p>It documents the system as currently implemented and explains the remaining work required to connect the application to a SharePoint-hosted Excel workbook.</p><p>The following components are already implemented:</p><ul><li><div><div><p>Local Excel workbook integration.</p></div></div></li><li><div><div><p>Resource parsing and normalization.</p></div></div></li><li><div><div><p>FAISS and TF-IDF index generation.</p></div></div></li><li><div><div><p>Versioned index storage and publishing.</p></div></div></li><li><div><div><p>Automatic detection of resource workbook changes.</p></div></div></li><li><div><div><p>Background resource monitoring.</p></div></div></li><li><div><div><p>Automatic search-engine reloading when a new index version is published.</p></div></div></li><li><div><div><p>Validation to prevent incomplete or unsuccessful index builds from replacing the active version.</p></div></div></li></ul><p>The remaining SharePoint work is concentrated in <code>resource_source.py</code>:</p><ul><li><div><div><p>Microsoft Graph authentication.</p></div></div></li><li><div><div><p>Retrieving SharePoint workbook metadata.</p></div></div></li><li><div><div><p>Downloading the Excel workbook.</p></div></div></li><li><div><div><p>Generating a SharePoint source fingerprint.</p></div></div></li></ul><p>The existing index-building and application update workflows are designed to work with either a local or SharePoint-hosted workbook. The SharePoint integration should therefore implement the existing resource-source interface without changing the rest of the application architecture.</p><div></div><h2>2. System Overview</h2><p>The Resource Finder is a Flask application that allows users to search a collection of resources stored in an Excel workbook.</p><p>The workbook is parsed into structured resource records. These records are then used to generate two search indexes:</p><ol><li><div><div><p><span>FAISS index:</span> Supports vector-based semantic similarity searching.</p></div></div></li><li><div><div><p><span>TF-IDF index:</span> Supports keyword-based text matching.</p></div></div></li></ol><p>The generated indexes and metadata are stored in version-specific directories. A separate file, <code>active_version.json</code>, identifies which version is currently active.</p><p>The application uses a background monitoring process to detect changes to the source workbook. When a change is detected, the system automatically rebuilds the search indexes and publishes a new version.</p><p>The Flask application then detects the newly published version and loads it without requiring a restart.</p><h3>2.1 System Architecture</h3><p>The system consists of four main stages:</p><ol><li><div><div><p>Resource source management.</p></div></div></li><li><div><div><p>Resource monitoring and index building.</p></div></div></li><li><div><div><p>Version management.</p></div></div></li><li><div><div><p>Search application and runtime loading.</p></div></div></li></ol><h4>Architecture diagram</h4><div><div><pre dir="ltr"><code>                  RESOURCE WORKBOOK
               Local Excel / SharePoint
                         |
                         v
                  resource_source.py
              load_resources()
              get_source_fingerprint()
                         |
              +----------+----------+
              |                     |
              v                     v
       resource_monitor.py    update_resources.py
       Checks for changes     Loads and parses workbook
       Checks stability       Writes metadata.json
       Triggers updates       Runs build_index.py
                              Validates index artifacts
                              Publishes new version
                                     |
                                     v
                           indexes/versions/&lt;version&gt;/
                           indexes/active_version.json
                                     |
                                     v
                              app.py (Flask)
                                     |
                                     v
                         SearchEngineManager
                         Checks active version
                         Loads new version if needed
                                     |
                                     v
                              SearchEngine
                         FAISS + TF-IDF + Metadata
                                     |
                                     v
                               Search Results</code></pre></div></div><h4>Important architectural distinction</h4><p>The resource monitor and Flask application run as separate processes.</p><p>The resource monitor is responsible for detecting workbook changes and publishing new index versions. It does not directly modify the search engine running inside Flask.</p><p>Instead, <code>SearchEngineManager</code> checks the active version when a search request is made. If a newer version has been published, it loads that version and replaces the currently loaded search engine only after successful initialization.</p><p>This separation allows the workbook, index-building process, and Flask application to operate independently.</p><div></div><h2>3. How the System Currently Works</h2><h3>3.1 Initial Resource Loading</h3><p>The resource source is controlled by the <code>RESOURCE_SOURCE</code> environment variable.</p><p>Currently, the application supports:</p><ul><li><div><div><p><code>local</code>: Loads the Excel workbook from the configured local file path.</p></div></div></li><li><div><div><p><code>sharepoint</code>: Intended to load the workbook from SharePoint once the Microsoft Graph implementation is completed.</p></div></div></li></ul><p>The local implementation is already functional.</p><p>When the update process requests resources, <code>resource_source.py</code>:</p><ol><li><div><div><p>Identifies the configured source.</p></div></div></li><li><div><div><p>Loads the Excel workbook.</p></div></div></li><li><div><div><p>Uses <code>indexer.py</code> to parse the workbook.</p></div></div></li><li><div><div><p>Uses <code>LocationDatabase</code> from <code>location_utils.py</code> during parsing.</p></div></div></li><li><div><div><p>Returns the normalized resource records to the update pipeline.</p></div></div></li></ol><p>The SharePoint implementation will follow the same process, except the workbook will first be downloaded from Microsoft Graph.</p><h3>3.2 Automatic Change Detection</h3><p><code>resource_monitor.py</code> runs independently of Flask.</p><p>At the configured polling interval, it calls:</p><div><div><pre dir="ltr"><code>get_source_fingerprint()</code></pre></div><div></div></div><p>This function identifies the current state of the resource workbook.</p><p>The monitor compares the returned fingerprint with the fingerprint stored in:</p><div><div><pre dir="ltr"><code>indexes/active_version.json</code></pre></div></div><p>If the fingerprints match, the workbook has not changed and no update is necessary.</p><p>If they differ, the monitor waits for the configured stability period and checks the fingerprint again.</p><p>This second check helps prevent the system from starting an update while someone is actively editing or saving the workbook.</p><p>If the fingerprint remains unchanged, the monitor triggers:</p><div><div><pre dir="ltr"><code>update_resources()</code></pre></div><div></div></div><h3>3.3 Index Building and Version Publishing</h3><p>The update process is handled by <code>update_resources.py</code>.</p><p>The process follows these steps:</p><ol><li><div><div><p>Acquires a file lock to prevent multiple index builds from running simultaneously.</p></div></div></li><li><div><div><p>Captures the source fingerprint before building.</p></div></div></li><li><div><div><p>Loads the workbook using <code>load_resources()</code>.</p></div></div></li><li><div><div><p>Creates a temporary build directory.</p></div></div></li><li><div><div><p>Writes the parsed resource records to <code>metadata.json</code>.</p></div></div></li><li><div><div><p>Runs <code>build_index.py</code> to generate the FAISS and TF-IDF artifacts.</p></div></div></li><li><div><div><p>Validates the generated files and their contents.</p></div></div></li><li><div><div><p>Checks that the number of FAISS vectors matches the number of metadata records.</p></div></div></li><li><div><div><p>Checks that the TF-IDF matrix dimensions match the vectorizer.</p></div></div></li><li><div><div><p>Captures the source fingerprint again.</p></div></div></li></ol><p>If the source fingerprint changed during the build, the update is discarded. This prevents the application from publishing an index built from a workbook that was modified during processing.</p><p>If validation succeeds, the completed build directory is moved into:</p><div><div><pre dir="ltr"><code>indexes/versions/&lt;version&gt;/</code></pre></div></div><p>Finally, <code>active_version.json</code> is updated to point to the new version.</p><p>The active pointer is written using an atomic replacement process. This prevents the application from reading a partially written version pointer.</p><h3>3.4 Automatic Search Engine Reloading</h3><p>The Flask application uses <code>SearchEngineManager</code> to manage the currently loaded search engine.</p><p>When a search request is received:</p><ol><li><div><div><p>The manager checks <code>active_version.json</code>.</p></div></div></li><li><div><div><p>It compares the active version with the version currently loaded in memory.</p></div></div></li><li><div><div><p>If the versions match, it uses the existing search engine.</p></div></div></li><li><div><div><p>If a newer version exists, it initializes a new <code>SearchEngine</code> using that version's index directory.</p></div></div></li><li><div><div><p>If initialization succeeds, the manager replaces the previous engine.</p></div></div></li><li><div><div><p>If initialization fails, the previously working engine remains available.</p></div></div></li></ol><p>This means a successful workbook update does not require restarting Flask.</p><div></div><h2>4. Project Files and Responsibilities</h2><p>The following table describes the main files and directories in the application.</p><div><div>
File / Directory | Purpose
-- | --
app.py | Flask application entry point. Defines the application routes, handles search requests, initializes SearchEngineManager, and exposes the API endpoints.
resource_source.py | Manages the resource source. Loads the workbook, selects between local and SharePoint sources, and generates source fingerprints.
resource_monitor.py | Background monitoring process. Checks for workbook changes, waits for source stability, and triggers index updates.
update_resources.py | Controls the index-building process. Loads resources, creates metadata, runs the index builder, validates the output, and publishes new versions.
search_engine_manager.py | Monitors the active index version and reloads the search engine when a new version is published.
search_engine.py | Contains the search functionality. Loads the FAISS index, TF-IDF artifacts, metadata, and supporting search data.
indexer.py | Parses and normalizes resource records from the Excel workbook.
build_index.py | Generates the FAISS and TF-IDF search artifacts from the parsed metadata.
location_utils.py | Contains location normalization, lookup, and filtering functionality.
locations.json | Contains location information used by the Flask application for location filters.
templates/ | Contains the HTML templates used by Flask.
static/ | Contains frontend CSS, JavaScript, and other static assets.
indexes/versions/ | Stores completed index versions.
indexes/active_version.json | Identifies the currently active index version and stores its source fingerprint.
indexes/.update.lock | File lock used to prevent concurrent index-building processes.

</div></div><div></div><h2>17. Microsoft Documentation References</h2><p>The following Microsoft documentation provides additional details for the SharePoint integration.</p><ol><li><div><div><p><span>MSAL Python: Client credentials flow</span><span><br></span><span><a href="https://learn.microsoft.com/en-us/entra/msal/python/advanced/client-credentials?utm_source=chatgpt.com"><span>https://learn.microsoft.com/en-us/entra/msal/python/advanced/client-credentials</span><span></span></a></span></p></div></div></li><li><div><div><p><span>Microsoft Graph: App-only authentication</span><span><br></span><span><a href="https://learn.microsoft.com/en-us/graph/auth-v2-service?utm_source=chatgpt.com"><span>https://learn.microsoft.com/en-us/graph/auth-v2-service</span><span></span></a></span></p></div></div></li><li><div><div><p><span>Microsoft Graph: Selected permissions for OneDrive and SharePoint</span><span><br></span><span><a href="https://learn.microsoft.com/en-us/graph/permissions-selected-overview?utm_source=chatgpt.com"><span>https://learn.microsoft.com/en-us/graph/permissions-selected-overview</span><span></span></a></span></p></div></div></li><li><div><div><p><span>Microsoft Graph: Download driveItem content</span><span><br></span><span><a href="https://learn.microsoft.com/en-us/graph/api/driveitem-get-content?view=graph-rest-1.0&amp;utm_source=chatgpt.com"><span>https://learn.microsoft.com/en-us/graph/api/driveitem-get-content?view=graph-rest-1.0</span><span></span></a></span></p></div></div></li><li><div><div><p><span>Microsoft Graph: Get a SharePoint site by path</span><span><br></span><span><a href="https://learn.microsoft.com/en-us/graph/api/site-getbypath?view=graph-rest-1.0&amp;utm_source=chatgpt.com"><span>https://learn.microsoft.com/en-us/graph/api/site-getbypath?view=graph-rest-1.0</span><span></span></a></span></p></div></div></li></ol><div></div><p><span>End of Guide</span></p></div></div></div><div></div></body></html><!--EndFragment-->
</body>
</html>Below is the complete developer guide in Markdown format. You can copy it directly into a `.md` file or paste it into your team's documentation.

# Resource Finder

## IT Implementation and Maintenance Guide

Audience: IT Team\
Purpose: Document the existing Resource Finder architecture, explain how the application operates, and provide the implementation steps for connecting the resource workbook to SharePoint through Microsoft Graph.

# 1. Purpose and Scope

This guide is intended for the IT team responsible for configuring, deploying, and maintaining the Resource Finder.

It documents the system as currently implemented and explains the remaining work required to connect the application to a SharePoint-hosted Excel workbook.

The following components are already implemented:

- Local Excel workbook integration.
- Resource parsing and normalization.
- FAISS and TF-IDF index generation.
- Versioned index storage and publishing.
- Automatic detection of resource workbook changes.
- Background resource monitoring.
- Automatic search-engine reloading when a new index version is published.
- Validation to prevent incomplete or unsuccessful index builds from replacing the active version.

The remaining SharePoint work is concentrated in `resource_source.py`:

- Microsoft Graph authentication.
- Retrieving SharePoint workbook metadata.
- Downloading the Excel workbook.
- Generating a SharePoint source fingerprint.

The existing index-building and application update workflows are designed to work with either a local or SharePoint-hosted workbook. The SharePoint integration should therefore implement the existing resource-source interface without changing the rest of the application architecture.

# 2. System Overview

The Resource Finder is a Flask application that allows users to search a collection of resources stored in an Excel workbook.

The workbook is parsed into structured resource records. These records are then used to generate two search indexes:

1. FAISS index: Supports vector-based semantic similarity searching.
2. TF-IDF index: Supports keyword-based text matching.

The generated indexes and metadata are stored in version-specific directories. A separate file, `active_version.json`, identifies which version is currently active.

The application uses a background monitoring process to detect changes to the source workbook. When a change is detected, the system automatically rebuilds the search indexes and publishes a new version.

The Flask application then detects the newly published version and loads it without requiring a restart.

## 2.1 System Architecture

The system consists of four main stages:

1. Resource source management.
2. Resource monitoring and index building.
3. Version management.
4. Search application and runtime loading.

### Architecture diagram

```
                  RESOURCE WORKBOOK
               Local Excel / SharePoint
                         |
                         v
                  resource_source.py
              load_resources()
              get_source_fingerprint()
                         |
              +----------+----------+
              |                     |
              v                     v
       resource_monitor.py    update_resources.py
       Checks for changes     Loads and parses workbook
       Checks stability       Writes metadata.json
       Triggers updates       Runs build_index.py
                              Validates index artifacts
                              Publishes new version
                                     |
                                     v
                           indexes/versions/<version>/
                           indexes/active_version.json
                                     |
                                     v
                              app.py (Flask)
                                     |
                                     v
                         SearchEngineManager
                         Checks active version
                         Loads new version if needed
                                     |
                                     v
                              SearchEngine
                         FAISS + TF-IDF + Metadata
                                     |
                                     v
                               Search Results
```

### Important architectural distinction

The resource monitor and Flask application run as separate processes.

The resource monitor is responsible for detecting workbook changes and publishing new index versions. It does not directly modify the search engine running inside Flask.

Instead, `SearchEngineManager` checks the active version when a search request is made. If a newer version has been published, it loads that version and replaces the currently loaded search engine only after successful initialization.

This separation allows the workbook, index-building process, and Flask application to operate independently.

# 3. How the System Currently Works

## 3.1 Initial Resource Loading

The resource source is controlled by the `RESOURCE_SOURCE` environment variable.

Currently, the application supports:

- `local`: Loads the Excel workbook from the configured local file path.
- `sharepoint`: Intended to load the workbook from SharePoint once the Microsoft Graph implementation is completed.

The local implementation is already functional.

When the update process requests resources, `resource_source.py`:

1. Identifies the configured source.
2. Loads the Excel workbook.
3. Uses `indexer.py` to parse the workbook.
4. Uses `LocationDatabase` from `location_utils.py` during parsing.
5. Returns the normalized resource records to the update pipeline.

The SharePoint implementation will follow the same process, except the workbook will first be downloaded from Microsoft Graph.

## 3.2 Automatic Change Detection

`resource_monitor.py` runs independently of Flask.

At the configured polling interval, it calls:

```
get_source_fingerprint()
```

This function identifies the current state of the resource workbook.

The monitor compares the returned fingerprint with the fingerprint stored in:

```
indexes/active_version.json
```

If the fingerprints match, the workbook has not changed and no update is necessary.

If they differ, the monitor waits for the configured stability period and checks the fingerprint again.

This second check helps prevent the system from starting an update while someone is actively editing or saving the workbook.

If the fingerprint remains unchanged, the monitor triggers:

```
update_resources()
```

## 3.3 Index Building and Version Publishing

The update process is handled by `update_resources.py`.

The process follows these steps:

1. Acquires a file lock to prevent multiple index builds from running simultaneously.
2. Captures the source fingerprint before building.
3. Loads the workbook using `load_resources()`.
4. Creates a temporary build directory.
5. Writes the parsed resource records to `metadata.json`.
6. Runs `build_index.py` to generate the FAISS and TF-IDF artifacts.
7. Validates the generated files and their contents.
8. Checks that the number of FAISS vectors matches the number of metadata records.
9. Checks that the TF-IDF matrix dimensions match the vectorizer.
10. Captures the source fingerprint again.

If the source fingerprint changed during the build, the update is discarded. This prevents the application from publishing an index built from a workbook that was modified during processing.

If validation succeeds, the completed build directory is moved into:

```
indexes/versions/<version>/
```

Finally, `active_version.json` is updated to point to the new version.

The active pointer is written using an atomic replacement process. This prevents the application from reading a partially written version pointer.

## 3.4 Automatic Search Engine Reloading

The Flask application uses `SearchEngineManager` to manage the currently loaded search engine.

When a search request is received:

1. The manager checks `active_version.json`.
2. It compares the active version with the version currently loaded in memory.
3. If the versions match, it uses the existing search engine.
4. If a newer version exists, it initializes a new `SearchEngine` using that version's index directory.
5. If initialization succeeds, the manager replaces the previous engine.
6. If initialization fails, the previously working engine remains available.

This means a successful workbook update does not require restarting Flask.

# 4. Project Files and Responsibilities

The following table describes the main files and directories in the application.

| File / Directory              | Purpose                                                                                                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `app.py`                      | Flask application entry point. Defines the application routes, handles search requests, initializes `SearchEngineManager`, and exposes the API endpoints. |
| `resource_source.py`          | Manages the resource source. Loads the workbook, selects between local and SharePoint sources, and generates source fingerprints.                         |
| `resource_monitor.py`         | Background monitoring process. Checks for workbook changes, waits for source stability, and triggers index updates.                                       |
| `update_resources.py`         | Controls the index-building process. Loads resources, creates metadata, runs the index builder, validates the output, and publishes new versions.         |
| `search_engine_manager.py`    | Monitors the active index version and reloads the search engine when a new version is published.                                                          |
| `search_engine.py`            | Contains the search functionality. Loads the FAISS index, TF-IDF artifacts, metadata, and supporting search data.                                         |
| `indexer.py`                  | Parses and normalizes resource records from the Excel workbook.                                                                                           |
| `build_index.py`              | Generates the FAISS and TF-IDF search artifacts from the parsed metadata.                                                                                 |
| `location_utils.py`           | Contains location normalization, lookup, and filtering functionality.                                                                                     |
| `locations.json`              | Contains location information used by the Flask application for location filters.                                                                         |
| `templates/`                  | Contains the HTML templates used by Flask.                                                                                                                |
| `static/`                     | Contains frontend CSS, JavaScript, and other static assets.                                                                                               |
| `indexes/versions/`           | Stores completed index versions.                                                                                                                          |
| `indexes/active_version.json` | Identifies the currently active index version and stores its source fingerprint.                                                                          |
| `indexes/.update.lock`        | File lock used to prevent concurrent index-building processes.                                                                                            |

### Important file relationships

- `resource_source.py` provides the workbook data to `update_resources.py`.
- `update_resources.py` calls `build_index.py`.
- `resource_monitor.py` calls `get_source_fingerprint()` and triggers `update_resources.py`.
- `search_engine_manager.py` monitors the active version.
- `search_engine.py` loads the selected index version.
- `app.py` uses `SearchEngineManager` to serve search requests.

The SharePoint implementation should remain isolated in `resource_source.py`.

# 5. Configuration and Environment Variables

The application uses environment variables to control its configuration.

These values can be supplied through the deployment environment, a `.env` file, or an organizational secrets-management system.

The application does not require a particular environment-variable management platform.

## 5.1 Existing Configuration Variables

| Variable                  | Used By               | Description                                                                   | Default                                       |
| ------------------------- | --------------------- | ----------------------------------------------------------------------------- | --------------------------------------------- |
| `RESOURCE_SOURCE`         | `resource_source.py`  | Selects the workbook source: `local` or `sharepoint`.                         | `local`                                       |
| `LOCAL_RESOURCE_FILE`     | `resource_source.py`  | Path to the local Excel workbook.                                             | `resources/Resource Bank reformatted v3.xlsx` |
| `RESOURCE_POLL_INTERVAL`  | `resource_monitor.py` | Number of seconds between source checks.                                      | `15`                                          |
| `RESOURCE_STABILITY_WAIT` | `resource_monitor.py` | Number of seconds between fingerprint checks when verifying source stability. | `3`                                           |

Configuration note: The current monitor reads `RESOURCE_POLL_INTERVAL` and `RESOURCE_STABILITY_WAIT`. Variables named `RESOURCE_POLL_SECONDS` or `RESOURCE_STABILITY_SECONDS` will not configure the current implementation.

## 5.2 SharePoint Configuration Variables

The following variables will be used by the SharePoint implementation.

| Variable                     | Description                                                                                   |
| ---------------------------- | --------------------------------------------------------------------------------------------- |
| `SHAREPOINT_TENANT_ID`       | Microsoft Entra tenant ID.                                                                    |
| `SHAREPOINT_CLIENT_ID`       | Application (client) ID of the registered Entra application.                                  |
| `SHAREPOINT_CLIENT_SECRET`   | Client secret used by the sample authentication implementation.                               |
| `SHAREPOINT_SITE_ID`         | SharePoint site ID. Used for identifying the site and configuring resource-level permissions. |
| `SHAREPOINT_DRIVE_ID`        | ID of the SharePoint document library containing the workbook.                                |
| `SHAREPOINT_ITEM_ID`         | Drive item ID of the Excel workbook.                                                          |
| `SHAREPOINT_TIMEOUT_SECONDS` | HTTP timeout for Microsoft Graph requests.                                                    |

The runtime implementation below uses the drive ID and item ID to access the workbook. The site ID is useful during provisioning and permission assignment but is not required by the sample runtime functions.

## 5.3 Example Local Configuration

```
RESOURCE_SOURCE=local

LOCAL_RESOURCE_FILE=resources/Resource Bank reformatted v3.xlsx

RESOURCE_POLL_INTERVAL=15
RESOURCE_STABILITY_WAIT=3
```

## 5.4 Example SharePoint Configuration

```
RESOURCE_SOURCE=sharepoint

RESOURCE_POLL_INTERVAL=15
RESOURCE_STABILITY_WAIT=3

SHAREPOINT_TENANT_ID=<entra-tenant-id>
SHAREPOINT_CLIENT_ID=<application-client-id>
SHAREPOINT_CLIENT_SECRET=<secret-from-secret-store>

SHAREPOINT_SITE_ID=<sharepoint-site-id>
SHAREPOINT_DRIVE_ID=<document-library-drive-id>
SHAREPOINT_ITEM_ID=<workbook-drive-item-id>

SHAREPOINT_TIMEOUT_SECONDS=60
```

Security: Actual credentials must be stored in the organization's approved secrets-management system. They must not be committed to source control or included in `.env.example`.

# 6. Starting and Operating the Current System

The Flask application and resource monitor run as separate processes.

For local development, start them independently:

Terminal 1:

```
python app.py
```

Terminal 2:

```
python resource_monitor.py
```

The Flask application is configured with:

```
debug=Falseuse_reloader=False
```

This prevents Flask's development reloader from creating duplicate application processes.

In a managed environment, the service supervisor should start and supervise both processes independently.

## 6.1 Application Status

The application exposes:

```
/api/status
```

This endpoint reports the active index version, the version currently loaded by the Flask process, and whether the versions match.

It can be used to confirm that a newly published index has been loaded by the application.

## 6.2 Location Data

The application also uses:

```
locations.json
```

This file is loaded by `app.py` at application startup and is used for location filtering.

It is separate from the Excel workbook update process. Updating the resource workbook does not automatically reload `locations.json`.

# 7. Microsoft SharePoint Integration

The remaining integration work is to connect `resource_source.py` to Microsoft SharePoint using Microsoft Graph.

The goal is to allow the application to use a SharePoint-hosted Excel workbook instead of a locally stored workbook.

The existing application already supports the necessary source interface:

```
load_resources()get_source_fingerprint()
```

The SharePoint implementation must provide these two functions.

The rest of the application should continue using the same resource-loading and index-building workflow.

## 7.1 Microsoft Graph Architecture

The SharePoint integration uses Microsoft Graph to access a specific Excel workbook.

The application needs two primary operations:

1\. Retrieve workbook metadata

This is used to detect changes to the workbook without downloading it.

```
GET https://graph.microsoft.com/v1.0/drives/{drive-id}/items/{item-id}?$select=id,name,eTag,cTag,size,lastModifiedDateTime
```

2\. Download workbook contents

This is used when a new index needs to be built.

```
GET https://graph.microsoft.com/v1.0/drives/{drive-id}/items/{item-id}/content
```

The first request retrieves the workbook's metadata.

The second retrieves the actual Excel file.

Microsoft Graph generally responds to the `/content` request with a redirect to a temporary, preauthenticated download URL. The HTTP client should follow the redirect and download the file immediately.

The application should not store the temporary download URL.

# 8. Microsoft Entra ID Authentication and Permissions

The application runs as a background service. It does not require an individual user to sign in whenever the resource monitor checks SharePoint.

For this reason, the integration uses application permissions and app-only authentication.

## 8.1 App Registration

The IT team should create or designate a confidential-client application registration in Microsoft Entra ID.

The application registration provides:

- Tenant ID.
- Client ID.
- Application permissions.
- Authentication credentials.

The application will use these credentials to request access tokens for Microsoft Graph.

## 8.2 Microsoft Graph Permissions

The application requires permission to read the designated SharePoint workbook.

The preferred approach is to use the narrowest resource-scoped permission model supported by the organization's Microsoft Graph configuration.

For example, Microsoft Graph supports:

```
Sites.Selected
```

This allows an application to be granted access to specific SharePoint sites rather than receiving unrestricted access to all SharePoint sites.

However, configuring `Sites.Selected` requires two separate steps:

1. Grant tenant administrator consent to the application permission.
2. Explicitly assign the application a role on the intended SharePoint site.

Consent alone does not give the application access to a site.

The application needs a read-level resource assignment to access the workbook.

If the organization prefers file-level access restrictions, IT can evaluate Microsoft's file-level Selected permissions, including `Files.SelectedOperations.Selected`, and the corresponding resource assignment.

### Important permission consideration

Microsoft's Graph documentation for the driveItem `/content` endpoint lists `Files.Read.All` as the least-privileged application permission for that operation.

Microsoft also provides Selected-permission models for restricting access to SharePoint resources.

IT should verify the exact permission requirements for the selected API calls and the organization's tenant configuration before approving the final permission model.

If the required download operation cannot be completed using the selected permission configuration, any broader permission should be an explicit security decision.

## 8.3 Authentication Method

The sample implementation in this guide uses a client secret and MSAL for Python.

For production environments, IT may prefer a certificate or an approved workload identity/managed identity if supported by the deployment environment.

Regardless of the authentication method, the application needs to obtain an app-only token for:

```
https://graph.microsoft.com/.default
```

The `.default` scope requests the application permissions that have already been configured and consented to for the Entra application.

## 8.4 Token Acquisition

The sample authentication flow uses:

```
authority = f"https://login.microsoftonline.com/{TENANT_ID}"client = msal.ConfidentialClientApplication(    client_id=CLIENT_ID,    authority=authority,    client_credential=CLIENT_SECRET,)result = client.acquire_token_for_client(    scopes=["https://graph.microsoft.com/.default"])
```

A successful response contains an `access_token`.

If authentication fails, the application should raise an error containing the returned Entra error code and description.

Access tokens and client secrets must never be written to application logs.

MSAL's confidential-client implementation also maintains an in-memory token cache while the process is running.

# 9. SharePoint Workbook Identification

The application uses three SharePoint identifiers during setup:

- Site ID.
- Drive ID.
- Item ID.

The runtime code uses the drive ID and item ID to retrieve the workbook.

## 9.1 Identify the Site

The site can be resolved using the Graph site-by-path endpoint:

```
GET https://graph.microsoft.com/v1.0/sites/{hostname}:/{relative-path}
```

For example, the hostname and relative path identify the SharePoint site containing the resource workbook.

The returned response contains the site's ID.

## 9.2 Identify the Document Library

For the site's default document library:

```
GET https://graph.microsoft.com/v1.0/sites/{site-id}/drive
```

The response contains the document library's drive ID.

If the workbook is stored in a different document library, IT should identify that library's drive ID instead.

## 9.3 Identify the Workbook

Once the drive ID is known, locate the Excel workbook within that document library.

The Graph API can retrieve a file by its known path or by browsing the drive's contents.

The returned `driveItem` contains the workbook's item ID.

IT should verify that:

- The returned item is a file.
- The file name matches the intended resource workbook.
- The file is located in the correct document library.
- The returned item ID corresponds to the workbook that should be monitored.

Record the resulting identifiers in the deployment configuration.

# 10. SharePoint Source Fingerprinting

One of the most important parts of the integration is generating a reliable source fingerprint.

The resource monitor uses this fingerprint to determine whether the workbook has changed.

Downloading the entire workbook every time the monitor checks for changes would be unnecessary and inefficient.

Instead, the SharePoint implementation should retrieve the workbook's metadata through Microsoft Graph.

## 10.1 Metadata Used for Fingerprinting

The Graph metadata request should retrieve:

| Metadata Field         | Purpose                                                     |
| ---------------------- | ----------------------------------------------------------- |
| `id`                   | Identifies the workbook.                                    |
| `eTag`                 | Identifies the current version of the item.                 |
| `cTag`                 | Provides a content-related change indicator when available. |
| `size`                 | Provides the workbook's current file size.                  |
| `lastModifiedDateTime` | Identifies when the workbook was last modified.             |

The implementation combines these values into a JSON object and generates a SHA-256 hash.

Example:

```
fingerprint_payload = {    "id": item["id"],    "eTag": item.get("eTag"),    "cTag": item.get("cTag"),    "size": item.get("size"),    "lastModifiedDateTime": item.get("lastModifiedDateTime"),}fingerprint = hashlib.sha256(    json.dumps(        fingerprint_payload,        sort_keys=True,        separators=(",", ":")    ).encode("utf-8")).hexdigest()
```

The resulting hash is returned by:

```
get_source_fingerprint()
```

## 10.2 Fingerprint Requirements

The implementation should:

- Verify that the returned item ID matches the configured workbook item ID.
- Confirm that Graph returned at least one usable change indicator.
- Generate a consistent hash from the metadata.
- Raise an exception if Graph cannot retrieve the metadata.
- Avoid returning a constant or placeholder fingerprint.

If the metadata request fails, the monitor must not assume that the workbook has remained unchanged.

## 10.3 How Fingerprinting Fits Into the Existing System

The fingerprint is used in three places:

1. `resource_monitor.py` checks whether the workbook has changed.
2. `update_resources.py` captures the fingerprint before the index build.
3. `update_resources.py` captures it again after the build.

This protects the application from publishing an index built from an outdated or changing workbook.

# 11. SharePoint Workbook Download and Parsing

When the monitor detects a change, `update_resources.py` calls:

```
load_resources()
```

When SharePoint is selected, this function should call:

```
load_sharepoint_resources()
```

The SharePoint loading process should:

1. Request the workbook's `/content` endpoint.
2. Follow the Graph redirect.
3. Download the workbook bytes.
4. Write the bytes to a temporary `.xlsx` file.
5. Pass the temporary file path to the existing `parse_workbook()` function.
6. Initialize `LocationDatabase` in the same way as the local source.
7. Return the normalized resource records.
8. Delete the temporary workbook file after parsing.

The SharePoint implementation should not duplicate the workbook parsing logic.

Both local and SharePoint sources should use:

```
parse_workbook()
```

This ensures that the same parsing and normalization rules are applied regardless of where the workbook is stored.

# 12. SharePoint Implementation: `resource_source.py`

The following implementation adds SharePoint support while preserving the existing local workbook workflow.

It includes:

- Microsoft Graph authentication through MSAL.
- Graph metadata retrieval.
- SharePoint source fingerprinting.
- Workbook downloading.
- Temporary file handling.
- Existing workbook parsing.
- Source selection through `RESOURCE_SOURCE`.

Replace the contents of `resource_source.py` with the implementation below after the IT team has confirmed the Graph permission model and configured the required environment variables.

```
from pathlib import Pathimport hashlibimport jsonimport osimport tempfilefrom functools import lru_cacheimport msalimport requestsfrom indexer import parse_workbookfrom location_utils import LocationDatabase# ----------------------------------------------------------# RESOURCE SOURCE CONFIGURATION# ----------------------------------------------------------RESOURCE_SOURCE = os.getenv("RESOURCE_SOURCE", "local").strip().lower()PROJECT_DIR = Path(__file__).resolve().parentLOCAL_RESOURCE_FILE = Path(os.getenv(    "LOCAL_RESOURCE_FILE",    str(PROJECT_DIR / "resources" / "Resource Bank reformatted v3.xlsx")))if not LOCAL_RESOURCE_FILE.is_absolute():    LOCAL_RESOURCE_FILE = PROJECT_DIR / LOCAL_RESOURCE_FILEGRAPH_BASE_URL = "https://graph.microsoft.com/v1.0"TENANT_ID = os.getenv("SHAREPOINT_TENANT_ID")CLIENT_ID = os.getenv("SHAREPOINT_CLIENT_ID")CLIENT_SECRET = os.getenv("SHAREPOINT_CLIENT_SECRET")DRIVE_ID = os.getenv("SHAREPOINT_DRIVE_ID")
```

## 12.1 Implementation Details

The implementation is designed to preserve the existing application architecture.

Important behavior:

- The local source remains available.
- SharePoint is selected through `RESOURCE_SOURCE=sharepoint`.
- The Graph metadata request is used for fingerprint checks.
- The workbook is downloaded only when the update pipeline needs to rebuild the indexes.
- The MSAL client is cached within the process.
- The `/content` redirect is followed automatically.
- The temporary workbook is deleted after parsing.
- Graph authentication and download errors are raised rather than silently ignored.
- An unsuccessful build does not replace the currently active index.

The implementation uses `SHAREPOINT_DRIVE_ID` and `SHAREPOINT_ITEM_ID` at runtime. `SHAREPOINT_SITE_ID` is used during IT provisioning and permission assignment.

# 13. Dependencies

The SharePoint implementation introduces two additional Python dependencies:

```
msal
requests
```

The existing project dependencies should also remain installed, including:

- Flask.
- FAISS.
- NumPy.
- scikit-learn.
- openpyxl.
- filelock.

Both `app.py` and `resource_monitor.py` must run in the same configured Python environment.

The project's pinned requirements file should remain the source of truth for deployed dependency versions.

# 14. IT Implementation and Verification Procedure

This section outlines the implementation sequence for enabling SharePoint as the resource source.

## Step 1: Identify the SharePoint Workbook

1. Confirm the SharePoint site URL.
2. Identify the document library containing the resource workbook.
3. Retrieve the SharePoint site ID.
4. Retrieve the document library drive ID.
5. Retrieve the workbook's driveItem ID.
6. Verify that the item ID points to the correct Excel workbook.

Record the three identifiers for the deployment configuration.

## Step 2: Configure Microsoft Entra ID

1. Create or identify the service application registration.
2. Configure the required Microsoft Graph application permissions.
3. Obtain tenant administrator consent.
4. Configure the appropriate resource-level permission assignment.
5. Verify that the application has read access to the intended SharePoint resource.
6. Create the approved authentication credential.
7. Store the credential in the organization's secret-management system.

## Step 3: Configure Environment Variables

Set:

```
RESOURCE_SOURCE=sharepoint

RESOURCE_POLL_INTERVAL=15
RESOURCE_STABILITY_WAIT=3

SHAREPOINT_TENANT_ID=<entra-tenant-id>
SHAREPOINT_CLIENT_ID=<application-client-id>
SHAREPOINT_CLIENT_SECRET=<secret-from-secret-store>

SHAREPOINT_SITE_ID=<sharepoint-site-id>
SHAREPOINT_DRIVE_ID=<document-library-drive-id>
SHAREPOINT_ITEM_ID=<workbook-drive-item-id>

SHAREPOINT_TIMEOUT_SECONDS=60
```

## Step 4: Verify Microsoft Graph Access

Using the configured application identity, test the metadata endpoint:

```
GET https://graph.microsoft.com/v1.0/drives/{drive-id}/items/{item-id}?$select=id,name,eTag,cTag,size,lastModifiedDateTime
```

Confirm that the response contains:

- The expected item ID.
- The expected workbook name.
- The workbook's version metadata.

Next, test the content endpoint:

```
GET https://graph.microsoft.com/v1.0/drives/{drive-id}/items/{item-id}/content
```

Confirm that the downloaded file is the intended Excel workbook and can be opened successfully.

## Step 5: Verify Fingerprinting

Set `RESOURCE_SOURCE=sharepoint` and call:

```
get_source_fingerprint()
```

Run it twice without modifying the workbook.

The two results should match.

Next, make a controlled test change to the workbook and save it to SharePoint.

After SharePoint has committed the change, call the function again.

The fingerprint should change.

## Step 6: Verify Workbook Parsing

Call:

```
load_sharepoint_resources()
```

Confirm that:

- The workbook downloads successfully.
- The temporary file is created.
- The existing parser processes the workbook.
- The expected resource records are returned.
- The temporary file is deleted afterward.

## Step 7: Verify the Index Update Process

Run:

```
python update_resources.py
```

Confirm that:

- A new version directory is created.
- The generated index artifacts pass validation.
- The source fingerprint is recorded.
- `active_version.json` points to the new version.
- The previous active version remains available.

## Step 8: Verify Automatic Monitoring

Start:

```
python resource_monitor.py
```

Make another controlled edit to the SharePoint workbook.

Confirm that:

1. The monitor detects the fingerprint change.
2. It waits for the source to stabilize.
3. It triggers the update process.
4. A new index version is published.
5. The Flask application loads the new version on a subsequent search request.

Use:

```
/api/status
```

to verify that the active and loaded index versions match.

# 15. Maintenance and Operational Behavior

## 15.1 Normal Workbook Updates

Once SharePoint integration is enabled, authorized staff can update the Excel workbook directly in its designated SharePoint location.

The normal workflow is:

1. Staff edit and save the workbook.
2. `resource_monitor.py` detects the changed metadata fingerprint.
3. The monitor waits for the source to stabilize.
4. `update_resources.py` downloads and parses the workbook.
5. The system rebuilds and validates the indexes.
6. A new index version is published.
7. `SearchEngineManager` loads the new version when the next search request is received.

No manual index build or Flask restart is part of the normal update workflow.

## 15.2 Failed Updates

The system is designed to preserve the last successfully published index.

If any of the following operations fail, the active index should remain unchanged:

- Microsoft Graph authentication.
- SharePoint metadata retrieval.
- Workbook download.
- Workbook parsing.
- Index generation.
- Index validation.
- Source fingerprint consistency checks.

The resource monitor logs the error and retries during a later polling cycle.

If the search engine cannot load a new version, `SearchEngineManager` retains the previously working engine.

## 15.3 Index Version Storage

Each successful index build is stored under:

```
indexes/versions/<version>/
```

The active version is identified in:

```
indexes/active_version.json
```

Older versions are not automatically deleted by the current update implementation.

Therefore, storage will grow as new versions are published.

Any future retention process must preserve:

- The currently active version.
- Any version still being used by a running application process.

## 15.4 Logging and Monitoring

The application provides logging at different stages.

| Component                  | Logged Information                                                                                 |
| -------------------------- | -------------------------------------------------------------------------------------------------- |
| `resource_monitor.py`      | Monitor startup, polling interval, detected changes, stability checks, update results, and errors. |
| `update_resources.py`      | Resource loading, record counts, index validation, version publishing, and failures.               |
| `app.py`                   | Flask application activity and API requests.                                                       |
| `search_engine_manager.py` | Active version checks and search-engine reload behavior.                                           |

Access tokens, client secrets, and temporary preauthenticated download URLs must never be included in logs.

# 16. Common Errors and Troubleshooting

| Error / Symptom                            | Likely Cause                                                                                                                                       |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `401 Unauthorized` from Graph              | Authentication issue, incorrect tenant/client ID, invalid credential, or expired credential.                                                       |
| `403 Forbidden` from Graph                 | Missing application permission, missing administrator consent, or missing resource-level Selected permission assignment.                           |
| `404 Not Found` for workbook               | Incorrect drive ID or item ID, workbook moved or deleted, or incorrect resource reference.                                                         |
| Fingerprint request fails                  | Graph metadata cannot be retrieved. The monitor should log the error and retry rather than assume the workbook is unchanged.                       |
| Empty workbook download                    | Incorrect item ID, failed download, or unexpected response from Graph.                                                                             |
| Workbook parses to zero resources          | The workbook structure or contents are not accepted by the existing parser. The active index remains unchanged.                                    |
| Source changes during index build          | The update pipeline discards the build because the workbook changed while it was being processed. The monitor retries after the source stabilizes. |
| Active version differs from loaded version | A new index has been published, but the Flask process has not yet loaded it. A subsequent search request triggers the version check.               |

# 17. Microsoft Documentation References

The following Microsoft documentation provides additional details for the SharePoint integration.

1. MSAL Python: Client credentials flow\
   [[https://learn.microsoft.com/en-us/entra/msal/python/advanced/client-credentials](https://learn.microsoft.com/en-us/entra/msal/python/advanced/client-credentials?utm_source=chatgpt.com)](https://learn.microsoft.com/en-us/entra/msal/python/advanced/client-credentials?utm_source=chatgpt.com)
2. Microsoft Graph: App-only authentication\
   [[https://learn.microsoft.com/en-us/graph/auth-v2-service](https://learn.microsoft.com/en-us/graph/auth-v2-service?utm_source=chatgpt.com)](https://learn.microsoft.com/en-us/graph/auth-v2-service?utm_source=chatgpt.com)
3. Microsoft Graph: Selected permissions for OneDrive and SharePoint\
   [[https://learn.microsoft.com/en-us/graph/permissions-selected-overview](https://learn.microsoft.com/en-us/graph/permissions-selected-overview?utm_source=chatgpt.com)](https://learn.microsoft.com/en-us/graph/permissions-selected-overview?utm_source=chatgpt.com)
4. Microsoft Graph: Download driveItem content\
   [[https://learn.microsoft.com/en-us/graph/api/driveitem-get-content?view=graph-rest-1.0](https://learn.microsoft.com/en-us/graph/api/driveitem-get-content?view=graph-rest-1.0&utm_source=chatgpt.com)](https://learn.microsoft.com/en-us/graph/api/driveitem-get-content?view=graph-rest-1.0\&utm_source=chatgpt.com)
5. Microsoft Graph: Get a SharePoint site by path\
   [[https://learn.microsoft.com/en-us/graph/api/site-getbypath?view=graph-rest-1.0](https://learn.microsoft.com/en-us/graph/api/site-getbypath?view=graph-rest-1.0&utm_source=chatgpt.com)](https://learn.microsoft.com/en-us/graph/api/site-getbypath?view=graph-rest-1.0\&utm_source=chatgpt.com)

End of Guide