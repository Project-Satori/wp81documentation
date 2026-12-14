# How to build a Windows Phone kernel driver

## Requirements

- [Install an SSH server on the phone](https://github.com/fredericGette/wp81sshd), in order to configure and start/stop the kernel driver.
- Visual Studio 2015
- Windows Driver Kit.
- Windows Phone Driver Kit. 

## WPF or WDM driver ?

WPF are the "modern" way to code a "Plug'n'Play aware" kernel driver. But it can only be started by the Plug'n'Play Manager when the device related to the driver is detected.    

WDM are the "old" way to code a kernel driver. This kind of driver is called a "legacy" driver because it is coded in the "NT V4 style".  
But the big advantage of a WDM driver is that it can be started and stopped like a service and it doesn't require to be attached to device.  

## Building on the computer

Open a Command Prompt in the folder containing your sources.  

Update the PATH environment variable:  
```
SET PATH=C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE\;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\x86_arm;C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin;%PATH%
```

Compile the sources:  
```
CL.exe /c /I"C:\Program Files (x86)\Windows Phone Kits\8.1\Include\km" /I"C:\Program Files (x86)\Windows Kits\8.1\Include\Shared" /I"C:\Program Files (x86)\Windows Kits\8.1\Include\km" /I"C:\Program Files (x86)\Windows Kits\8.1\Include\wdf\kmdf\1.11" /I"C:\Program Files (x86)\Windows Kits\8.1\Include\km\crt" /Zi /W4 /Od /D _ARM_ /D ARM /D _USE_DECLSPECS_FOR_SAL=1 /D STD_CALL /D DEPRECATE_DDK_FUNCTIONS=1 /D MSC_NOOPT /D _WIN32_WINNT=0x0602 /D WINVER=0x0602 /D WINNT=1 /D NTDDI_VERSION=0x06020000 /D DBG=1 /D _ARM_WINAPI_PARTITION_DESKTOP_SDK_AVAILABLE=1 /D KMDF_VERSION_MAJOR=1 /D KMDF_VERSION_MINOR=11 /Zp8 /Gy /Zc:wchar_t- /Zc:forScope- /GR- /FI"C:\Program Files (x86)\Windows Kits\8.1\Include\Shared\warning.h" /kernel /GF -cbstring /d1import_no_registry /d2AllowCompatibleILVersions /d2Zi+ driver.c
```

Generate the .sys:  
```
link.exe  /VERSION:"6.3" /INCREMENTAL:NO /LIBPATH:"C:\Program Files (x86)\Windows Phone Kits\8.1\lib\win8\km\ARM" /WX "C:\Program Files (x86)\Windows Kits\8.1\lib\winv6.3\UM\ARM\armrt.lib" "C:\Program Files (x86)\Windows Kits\8.1\lib\win8\KM\arm\BufferOverflowFastFailK.lib" "C:\Program Files (x86)\Windows Kits\8.1\lib\win8\KM\arm\ntoskrnl.lib" "C:\Program Files (x86)\Windows Kits\8.1\lib\win8\KM\arm\hal.lib" "C:\Program Files (x86)\Windows Kits\8.1\lib\win8\KM\arm\wmilib.lib" "C:\Program Files (x86)\Windows Kits\8.1\lib\wdf\kmdf\arm\1.11\WdfLdr.lib" "C:\Program Files (x86)\Windows Kits\8.1\lib\wdf\kmdf\arm\1.11\WdfDriverEntry.lib" "C:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\km\arm\wdmsec.lib" /NODEFAULTLIB /NODEFAULTLIB:oldnames.lib /MANIFEST:NO /DEBUG /SUBSYSTEM:NATIVE,"6.02" /STACK:"0x40000","0x2000" /Driver /OPT:REF /OPT:ICF /ENTRY:"FxDriverEntry" /RELEASE  /MERGE:"_TEXT=.text;_PAGE=PAGE" /MACHINE:ARM /PROFILE /kernel /IGNORE:4078,4221,4198 /osversion:6.3 /pdbcompress /debugtype:pdata driver.obj
```

## Signing on the computer

While KD is active and attached, Windows may relax its normal driver signature checks. This means an unsigned driver may be loaded successfully during kernel debugging.

However, once KD is disabled or disconnected, normal driver signature enforcement applies again. **You must sign your driver, either directly in the `.sys` file or through a `.cat` catalog file.** Otherwise, Windows Phone refuses to start it.

> [!NOTE]
> Even with "testsigning" activated by `bcdedit.exe` or with [CMD.Injector](https://github.com/fadilfadz01/CMD.Injector_WP8), you must sign your driver. Test signing does not mean that unsigned drivers are accepted.
>
> The phone must be unlocked by a version 2.9+ of [WPInternals](https://github.com/ReneLergner/WPinternals) to be able to activate the "testsigning" in the BCD registry.
```cmd
> sc start xxxDRIVER
[SC] StartService FAILED 577:

Windows cannot verify the digital signature for this file. A recent hardware or software change might have installed a file that is signed incorrectly or damaged,
or that might be malicious software from an unknown source.
```

Open a Command Prompt in the folder containing your unsigned `.sys`.

Execute step 1 and 2 only once in your environment. Only the signing step must be executed each time you build the driver.

### 1. Create a self-signed Certificate

```bat
"C:\Program Files (x86)\Windows Kits\8.1\bin\x64\makecert.exe" -r -pe -a sha256 -len 2048 -ss PrivateCertStore -n "CN=Wp81TestSigning" -eku 1.3.6.1.5.5.7.3.3 Wp81TestSigning.cer
```

### 2. Trust the certificate by adding it to Root to make the chain valid

```bat
"C:\Program Files (x86)\Windows Kits\8.1\bin\x64\certmgr.exe" /add Wp81TestSigning.cer /s /r localMachine root
```

### 3. Sign the driver

There are two ways to sign the driver. Choose either one depending on your deployment method.

#### Option A: Embedded signature (`.sys`)

Sign the driver directly:

```bat
"C:\Program Files (x86)\Windows Kits\8.1\bin\x86\signtool.exe" sign /v /fd sha256 /s PrivateCertStore /n Wp81TestSigning MyDriver.sys
```

#### Option B: Catalog signature (`.cat`)

Instead of embedding a signature in the `.sys`, you can sign a catalog file (`.cat`) containing the driver's hash.

First, generate the catalog file for your driver package using `Inf2Cat`. Make sure the catalog includes the exact `.sys` file you intend to deploy.

Then sign the catalog:

```bat
"C:\Program Files (x86)\Windows Kits\8.1\bin\x86\signtool.exe" sign /v /fd sha256 /s PrivateCertStore /n Wp81TestSigning MyDriver.cat
```

The `.sys` file does not need an embedded signature when it is covered by a valid and trusted catalog. The catalog must be available to Windows Phone during driver installation and verification.

> [!NOTE]
> The catalog signature only covers files whose hashes are included in the catalog. Rebuild and regenerate the catalog whenever the driver binary changes.

> [!NOTE]
> Extended Key Usage `1.3.6.1.5.5.7.3.3` is the OID (Object Identifier) for Code Signing.
>
> Instead of `makecert.exe` and `certmgr.exe`, you can use `New-SelfSignedCertificate` in PowerShell on Windows 10:
>
> ```powershell
> New-SelfSignedCertificate -Subject "CN=Wp81TestSigning" -Type CodeSigningCert -KeyAlgorithm RSA -KeyLength 2048 -HashAlgorithm SHA256 -CertStoreLocation Cert:\CurrentUser\My
> ```

## Deploy and start the driver on the phone

Copy the .sys file in the shared folder of the phone: `C:\Data\USERS\Public\Documents`  
> [!NOTE]
> When you connect your phone with a USB cable, this folder is visible in the Explorer of your computer. And in the phone, this folder is mounted in `C:\Data\USERS\Public\Documents` 

_The rest of the process must be executed on the phone within an SSH session._  

Configure the driver in the registry by using the sc.exe command:  
```
sc create myDriver type= kernel binPath= C:\Data\USERS\Public\Documents\driver.sys
```

### WDM driver

You can directly start the driver:  
```
sc start myDriver
```

...and stop it when you want:  
```
sc stop myDriver
```

### WDF driver

> [!WARNING]
> This section is a "work in progress".

You have to change the _start type_ of the driver (_demand\_start_ by default) to _system\_start_:  
```
sc config myDriver start= system
```

The driver will be started at the boot of the system:  
```
powertool -reboot
```

> [!NOTE]
> You can also activate a log of the drivers started at boot:  
> `bcdedit /set {current} bootlog yes`
> And after the boot, look at the content of the file `C:\Windows\ntbtlog.txt`  
