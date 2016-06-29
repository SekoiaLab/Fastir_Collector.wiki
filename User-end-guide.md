# Binary
At the moment, every versions of Windows since Windows XP (both 32 and 64 bits) are supported by FastIR Collector.
The binaries are available on the GitHub of CERT SEKOIA at the following address:
https://github.com/SekoiaLab/Fastir_Collector/tree/master/build

# End user guide
FastIR Collector requires administrative rights in order to collect all the necessary elements for the analysis.
As such, on Windows Vista and above:
## 1. In the same directory containing the binary, right clic on **FastIR_x64.exe** and select "Run as administrator"

![](http://www.sekoia.fr/blog/wp-content/uploads/2016/06/run_as_administrator.png)

A command prompt appears:

![](http://www.sekoia.fr/blog/wp-content/uploads/2016/06/FastIR_start_x64_empty.png)

It then starts the collection, printing the status of the collection process:

![](http://www.sekoia.fr/blog/wp-content/uploads/2016/06/FastIR_start_x64.png)

After a few minutes, the command prompt automatically closes and a new folder called **output** appears in the folder containing the FastIR Collector binary:

![](http://www.sekoia.fr/blog/wp-content/uploads/2016/06/Output_folder.png)

If the collection successfully completes, the output folder should contain another folder called `<DATE>_<HOUR>` of the execution. It contains several files:

![](http://www.sekoia.fr/blog/wp-content/uploads/2016/06/Collect_output.png)

If only three elements appear in this folder, it means the binary has not been executed under administrative rights.

## 2- Once all the elements have been collected, compress the output folder using a program such as 7-zip:

![](http://www.sekoia.fr/blog/wp-content/uploads/2016/06/zip_archive.png)

## 3- Send the compressed file in an encrypted email at cert@sekoia.fr.

# Encryption of communications with the CERT SEKOIA

In order to encrypt the message using GPG, **download the public key of the CERT SEKOIA** from the SKS server at the following address:

* https://hkps.pool.sks-keyservers.net/pks/lookup?op=get&search=0x741E73BBB2317527
* User ID: CERT Sekoia
* Key ID: B2317527
* Fingerprint: 3B8C 4856 2B01 B4EF 0D04 C0C9 741E 73BB B231 7527

This is the preferred way of communications.
If GPG is not supported, the S/MIME functionality can also be used. Each side first needs to accept the root CA of the other side. Then, an email exchange needs to be done in order to exchange signatures.
Finally, the archive can also be encrypted using password-protected archives (using 7-zip for example) or encryption software such as AxCrypt. The password should then be sent using another channel such as phone calls or SMS.
