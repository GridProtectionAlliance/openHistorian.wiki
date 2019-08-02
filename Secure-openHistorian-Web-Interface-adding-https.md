## Adding Transport Layer Security (TLS/SSL) to the Self-Hosted openHistorian Web Interface

Note that these instructions target a Windows deployment. Instructions for non-Windows platforms running with [Mono](https://www.mono-project.com/) will have similar instructions but instead use the `httpcfg` tool:

http://manpages.ubuntu.com/manpages/xenial/man1/httpcfg.1.html

### Adding SSL

1) [Create a self-signed](#creating-a-trusted-self-signed-certificate-windows) or [obtain](https://letsencrypt.org/) an SSL certificate
> Note that certificate must be installed to _Local Computer / Personal / Certificates_ in order for it to be associated with self-hosted web port.
2) Copy the "thumbprint" from the certificate details with no spaces - this will become the `certhash` parameter value replacing `YOUR_CERT_HASH` in the commands below.
3) Open an administrator command prompt and run the following commands:
```
netsh http add sslcert ipport=[::0]:8181 appid="{F65126E5-E27A-49DF-8188-1CDE74FE15F3}" certhash=YOUR_CERT_HASH

netsh http add sslcert ipport=0.0.0.0:8181 appid="{F65126E5-E27A-49DF-8188-1CDE74FE15F3}" certhash=YOUR_CERT_HASH

netsh http add urlacl url=https://+:8181/ user=Everyone
```
> Port `8181` is selected as the _secure_ port for SSL binding here since port `8180` is preconfigured for non-SSL bindings, i.e., `http`, by default during installation. You will need to delete the existing _urlacl_ bindings for `8080` if you want to continue to use the original port, see [removing ssl](#removing-ssl) section below. Currently the self-hosted web service only listens on one port, so its usage will be SSL or not.

> The `appID` parameter came from the `[assembly: Guid("value")]` from `AssemblyInfo.cs` in the `openHistorian` service.
4) Make sure `openHistorian` service is not running and update the following setting in the `openHistorian.exe.config` file:
```
<add name="WebHostURL" value="https://+:8181" description="The web hosting URL for remote system management." encrypted="false" />
```
> Note that you can also run the `XML Configuration Editor` for the openHistorian to make this change. Using this tool, navigate to the `systemSettings` section and find the key called `WebHostURL` changing the value from `http://+:8180` to `https://+:8181`. Clicking `Save Settings` will stop the openHistorian service, save the configuration change and automatically restart the openHistorian.
5) Make sure when navigating to openHistorian to use the new port and specify `https`:

[`https://localhost:8181/`](https://localhost:8181/)

### Removing SSL

1) Open an administrator command prompt and run the following commands:
```
netsh http delete sslcert ipport=[::0]:8181

netsh http delete sslcert ipport=0.0.0.0:8181

netsh http delete urlacl url=https://+:8181/
```
2) Ensuring `openHistorian` service is not running, update the following setting in the `openHistorian.exe.config` file changing the value from `https://+:8181` back to `http://+:8180`:
```
<add name="WebHostURL" value="http://+:8180" description="The web hosting URL for remote system management." encrypted="false" />
```

### Creating a Trusted Self-Signed Certificate (Windows)

**_Steps 1-2 create the self-signed certificate:_**

1) Run `Windows PowerShell` as an Administrator
2) Run the following PowerShell command:
```
New-SelfSignedCertificate -FriendlyName "openHistorian Self-Signed Certificate" -DnsName openHistorianSSL, localhost -CertStoreLocation "cert:\LocalMachine\My" -NotAfter (Get-Date).AddYears(3)
```
> Note that the `-NotAfter (Get-Date).AddYears(3)` parameter at the end of the command says the certificate will expire in three years.

> Also, the `Thumbprint` value shown on the screen after the PowerShell command successfully ran will be needed for step 3 when [adding ssl](#adding-ssl). Go ahead and copy this and save it for later as this will be the replacement value for `YOUR_CERT_HASH`.

**_Steps 3-12 add the certificate to the Windows trusted certificate store:_**

3) Run `mmc.exe'
4) Press `Ctrl+M` (or select `File > Add/Remove Snap-in...`)
5) Select `Certificates` and click `Add`
6) Select `Computer account` and click `Next >`
7) Make sure `Local computer: (the computer the console is running on)` is selected and click `Finish` then `OK`
8) Navigate to the `Console Root / Certificates (Local Computer) / Personal / Certificates` folder
9) Right-click on `openHistorianSSL` certificate and select `Copy`
10) Navigate to the `Console Root / Certificates (Local Computer) / Trusted Root Certification Authorities / Certificates` folder
11) Right-click on the `Certificates` sub-folder of `Trusted Root Certification Authorities` in the tree and select `Paste`
12) The `openHistorianSSL` certificate should now be in the `Trusted Root Certification Authorities / Certificates` folder and be trusted by the local system


