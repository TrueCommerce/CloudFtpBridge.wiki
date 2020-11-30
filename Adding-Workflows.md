1. Open the Cloud FTP Bridge admin panel in a browser and navigate to the **Workflows** page.

2. Click **New Workflow** in the lower-left corner.

3. Provide a workflow name. This is simply a display name, so it can be anything descriptive.

4. Choose a **Source File System**. This is the location file will be transferred FROM by the workflow. Available settings will change based on the selected file system type.

5. Choose a **Destination File System**. This is the location file will be transferred TO by the workflow. Available settings will change based on the selected file system type.

6. Click **Save**

***

<details>
<summary>v2.7.0 and earlier</summary>

1. In the Cloud FTP Bridge UI, navigate to the **Workflows** tab.

2. Click **Add Workflow** in the lower-left corner.

3. Provide a workflow name. This is simply a display name, so it can be anything descriptive.

4. Choose a **Direction** for the workflow. ***Inbound*** workflows transfer files from an FTP server to a local directory. ***Outbound*** workflows transfer files from a local directory to an FTP server.

5. Choose the **FTP Server** that should be used for this workflow.

6. *Optionally* provide a **Remote Path** that is relative to the path set (if any) at the [server level](adding-servers). If this and the server level path are left blank, the default working directory will be used.

7. Provide the full **Local Path** to the local directory that should be used for this workflow.

8. *Optionally* provide a file name filter. Filters are any valid [regular expression](https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-language-quick-reference). Each file name in the source folder will be tested against the expression and names that do not match will be ignored.

9. Click **Save**.
</details>