Wexflow is modular. A workflow executes a set of tasks. The user can choose between the built-in tasks that come with Wexflow or create his own custom [tasks](https://github.com/aelassas/Wexflow/wiki/Custom-Tasks).

Every task is a module which can be enabled, disabled or replaced. Wexflow provides 100+ built-in tasks.

\*: The task is not available in the .NET Core version.

\*\*: The task is available in the .NET Core version only.

1. [File system tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#file-system-tasks)
2. [Encryption tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#encryption-tasks)
3. [Compression tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#compression-tasks)
4. [Iso tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#iso-tasks)
5. [Speech tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#speech-tasks)
6. [Hashing tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#hashing-tasks)
7. [Process tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#process-tasks)
8. [Network tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#network-tasks)
9. [XML tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#xml-tasks)
10. [SQL tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#sql-tasks)
11. [WMI tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#wmi-tasks)
12. [Image tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#image-tasks)
13. [Audio and video tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#audio-and-video-tasks)
14. [Email tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#email-tasks)
15. [Workflow tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#workflow-tasks)
16. [Social media tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#social-media-tasks)
17. [Waitable tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#waitable-tasks)
18. [Reporting tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#reporting-tasks)
19. [Web tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#web-tasks)
20. [Script tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#script-tasks)
21. [JSON and YAML tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#json-and-yaml-tasks)
22. [Entities tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#entities-tasks)
23. [Flowchart tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#flowchart-tasks)
24. [Approval tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#approval-tasks)
25. [Notification tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#notification-tasks)
26. [SMS tasks](https://github.com/aelassas/Wexflow/wiki/Tasks#sms-tasks)


# File system tasks

These tasks allow to create, copy, move, rename or delete files and directories on a file system. These tasks allow also to check whether a collection of remote or local files and/or directories exists. These tasks allow also to check whether two files are the same and allow also to calculate the diff of two files.

- [FilesLoader](https://github.com/aelassas/wexflow/wiki/FilesLoader): This task loads a collection of files located in folders or through the file option.
- [FilesLoaderEx](https://github.com/aelassas/wexflow/wiki/FilesLoaderEx): This task loads a collection of files located in folders or through the file option. This task is inherited from FilesLoader task, but by default result is empty, you must configure file system attributes rules to populate result.
- [FilesCopier](https://github.com/aelassas/wexflow/wiki/FilesCopier): This task copies a collection of files to a destination folder.
- [FilesMover](https://github.com/aelassas/wexflow/wiki/FilesMover):  This task moves a collection of files to a destination folder.
- [FilesRemover](https://github.com/aelassas/wexflow/wiki/FilesRemover): This task deletes a collection of files.
- [FilesRenamer](https://github.com/aelassas/wexflow/wiki/FilesRenamer): This task allows to rename a collection of files on a file system. The Xslt task can be used along with the ListFiles task to create new file names.
- [FilesExist](https://github.com/aelassas/wexflow/wiki/FilesExist): This task checks whether a collection of files and/or directories exists.
- [FilesEqual](https://github.com/aelassas/wexflow/wiki/FilesEqual): This task checks whether two files are the same.
- [FilesDiff*](https://github.com/aelassas/wexflow/wiki/FilesDiff): This task calculates the diff of two files.
- [FilesConcat](https://github.com/aelassas/wexflow/wiki/FilesConcat): This task concatenates a collection of files.
- [FilesJoiner](https://github.com/aelassas/wexflow/wiki/FilesJoiner): This task concatenates a collection of files. This task should be used to join and restore original file splitted with "FilesSplitter" task. Original file name is restored from splitted file name with end part "_N".
- [FilesConcat](https://github.com/aelassas/wexflow/wiki/FilesConcat): This task splits files into chunks.
- [FilesInfo](https://github.com/aelassas/wexflow/wiki/FilesInfo): This task generates files information of a collection of files and writes the results in an XML file. The format of the output XML file is described in the documentation of the task.
- [Touch](https://github.com/aelassas/wexflow/wiki/Touch): This task creates a collection of empty files.
- [ListFiles](https://github.com/aelassas/wexflow/wiki/ListFiles): This task lists all the files loaded by the workflow tasks in the logs. This task is useful for resolving issues.
- [Mkdir](https://github.com/aelassas/wexflow/wiki/Mkdir): This task creates a collection of folders.
- [Rmdir](https://github.com/aelassas/wexflow/wiki/Rmdir): This task deletes a collection of folders.
- [Movedir](https://github.com/aelassas/wexflow/wiki/Movedir): This task moves a folder and allows to overwrite the destination folder.
- [FileSystemWatcher](https://github.com/aelassas/wexflow/wiki/FileSystemWatcher): This task watches a hot folder and triggers tasks on file created, changed or deleted.

# Encryption tasks

These tasks allow to encrypt and decrypt any type of files of any size. These tasks allow also to encrypt and decrypt text based files.

- [FilesEncryptor](https://github.com/aelassas/wexflow/wiki/FilesEncryptor): This task encrypts a collection of files.
- [FilesDecryptor](https://github.com/aelassas/wexflow/wiki/FilesDecryptor): This task decrypts the files crypted by the task FilesEncryptor.
- [TextsEncryptor](https://github.com/aelassas/wexflow/wiki/TextsEncryptor): This task encrypts a collection of text based files.
- [TextsDecryptor](https://github.com/aelassas/wexflow/wiki/TextsDecryptor): This task decrypts the files crypted by the task TextsEncryptor.

# Compression tasks

These tasks allow to create a .zip, a .tar, a .tar.gz or a .7z from a collection of files. These tasks allow also to extract .zip, .tar, .tar.gz, .rar or .7z archives.

- [Zip](https://github.com/aelassas/wexflow/wiki/Zip): This task creates a zip archive from a collection of files.
- [Tar](https://github.com/aelassas/wexflow/wiki/Tar): This task creates a tar archive from a collection of files.
- [Tgz](https://github.com/aelassas/wexflow/wiki/Tgz): This task creates a tar.gz archive from a collection of files.
- [SevenZip*](https://github.com/aelassas/wexflow/wiki/SevenZip): This task creates a .7z archive from a collection of files.
- [Unzip](https://github.com/aelassas/wexflow/wiki/Unzip): This task extracts ZIP archives.
- [Untar](https://github.com/aelassas/wexflow/wiki/Untar): This task extracts TAR archives.
- [Untgz](https://github.com/aelassas/wexflow/wiki/Untgz): This task extracts TAR.GZ archives.
- [Unrar*](https://github.com/aelassas/wexflow/wiki/Unrar): This task extracts RAR archives.
- [UnSevenZip*](https://github.com/aelassas/wexflow/wiki/UnSevenZip): This task extracts 7Z archives.

# Iso tasks

These tasks allow to create a .iso from a source folder and to extract a .iso to a destination folder.

- [IsoCreator*](https://github.com/aelassas/wexflow/wiki/IsoCreator): This task creates a .iso from a source folder.
- [IsoExtractor*](https://github.com/aelassas/wexflow/wiki/IsoExtractor): This task extracts .iso files.

# Speech tasks

These tasks allow to convert text to speech and speech to text.

- [TextToSpeech*](https://github.com/aelassas/wexflow/wiki/TextToSpeech): This task converts text files to speech.
- [SpeechToText*](https://github.com/aelassas/wexflow/wiki/SpeechToText): This task converts audio files to text files.

# Hashing tasks

These tasks allow to generate MD5, SHA-1, SHA-256 and SHA-512 hashes of a collection of files.

- [Md5](https://github.com/aelassas/wexflow/wiki/Md5): This task generates MD5 sums of a collection of files and writes the results in an XML file. The format of the output XML file is described in the documentation of the task.
- [Sha1](https://github.com/aelassas/wexflow/wiki/Sha1): This task generates SHA-1 hashes of a collection of files and writes the results in an XML file. The format of the output XML file is described in the documentation of the task.
- [Sha256](https://github.com/aelassas/wexflow/wiki/Sha256): This task generates SHA-256 hashes of a collection of files and writes the results in an XML file. The format of the output XML file is described in the documentation of the task.
- [Sha512](https://github.com/aelassas/wexflow/wiki/Sha512): This task generates SHA-512 hashes of a collection of files and writes the results in an XML file. The format of the output XML file is described in the documentation of the task.

# Process tasks

These tasks allow to start or kill processes on the workflow server. They also allow to retrieve information about a process.

- [ProcessLauncher](https://github.com/aelassas/wexflow/wiki/ProcessLauncher): This task launches a process. If the process generates a file as output It is possible to pass a collection of files to the task so that for each file an output file will be generated through the process. Read the documentation of the task for further informations.
- [ProcessKiller*](https://github.com/aelassas/wexflow/wiki/ProcessKiller): This task kills a process.
- [ProcessInfo](https://github.com/aelassas/wexflow/wiki/ProcessInfo): This task shows information about a process.
- [SshCmd](https://github.com/aelassas/wexflow/wiki/SshCmd): This task executes an SSH command.

# Network tasks

These task allow to list, upload, download or delete files over FTP, FTPS or SFTP. These tasks allow also to download files over HTTP or HTTPS. These tasks allow also to download torrent files, to ping servers and to execute GET/POST/PUT/PATCH/DELETE requests.

- [Ftp](https://github.com/aelassas/wexflow/wiki/Ftp): This task allows to list, upload, download or delete files over FTP, FTPS or SFTP.
- [Http](https://github.com/aelassas/wexflow/wiki/Http): This task allows to downoad files over HTTP or HTTPS.
- [HttpGet](https://github.com/aelassas/wexflow/wiki/HttpGet): This task executes a GET request.
- [HttpPost](https://github.com/aelassas/wexflow/wiki/): This task executes a POST request.
- [HttpPut](https://github.com/aelassas/wexflow/wiki/HttpPut): This task executes a PUT request.
- [HttpPatch](https://github.com/aelassas/wexflow/wiki/HttpPatch): This task executes a PATCH request.
- [HttpDelete](https://github.com/aelassas/wexflow/wiki/HttpDelete): This task executes a DELETE request.
- [Torrent](https://github.com/aelassas/wexflow/wiki/Torrent): This task downloads torrent files.
- [Ping](https://github.com/aelassas/wexflow/wiki/Ping): This is a flowchart task that checks whether a server responds to a ping request or not.

# XML tasks

These tasks allow to work with XML and CSV data. XSLT can be used along with XPath to generate XML documents. XSLT 1.0 and XSLT 2.0 are supported.

- [CsvToXml](https://github.com/aelassas/wexflow/wiki/CsvToXml): This task transforms a CSV file to an XML file.
- [XmlToCsv](https://github.com/aelassas/wexflow/wiki/XmlToCsv): This task transforms an XML file to a CSV file. The format of the input XML file is described in the documentation of the task.
- [Xslt](https://github.com/aelassas/wexflow/wiki/Xslt): This task transforms a collection of XML files. It is possible to use XSLT 1.0 processor or XSLT 2.0 processor.
- [Guid](https://github.com/aelassas/wexflow/wiki/Guid): This task generates Guids and outputs the result in an XML file.

# SQL tasks

These tasks allow to execute SQL scripts. These tasks supports Microsoft Sql Server, Microsoft Access, Oracle, MySql, SQLite, PostGreSql and Teradata. These tasks can be used for bulk insert, for database updates, for database cleanup, for rebuilding indexes, for reorganizing indexes, for shrinking databases, for updating statistics, for transfering database data and so on. These tasks allow also to export SQL data to XML or CSV and to import CSV data to a database. These tasks allow also to backup and restore databases.

- [Sql](https://github.com/aelassas/wexflow/wiki/Sql): This task executes SQL scripts. It supports Microsoft Sql Server, Microsoft Access, Oracle, MySql, SQLite, PostGreSql and Teradata.
- [SqlToXml](https://github.com/aelassas/wexflow/wiki/SqlToXml): This task executes SQL scripts and outputs the results in XML files. It supports Microsoft Sql Server, Microsoft Access, Oracle, MySql, SQLite, PostGreSql and Teradata.
- [SqlToCsv](https://github.com/aelassas/wexflow/wiki/SqlToCsv): This task executes SQL scripts and outputs the results in CSV files. It supports Microsoft Sql Server, Microsoft Access, Oracle, MySql, SQLite, PostGreSql and Teradata.
- [CsvToSql](https://github.com/aelassas/wexflow/wiki/CsvToSql): This task converts CSV files to SQL scripts (SQL Server Insert only).

# WMI tasks

- [Wmi*](https://github.com/aelassas/wexflow/wiki/Wmi): This task executes a WMI query and outputs the results in an XML file. The format of the output XML file is described in the documentation of the task.

# Image tasks

These tasks allow to convert images to the following formats Bmp, Emf, Exif, Gif, Icon, Jpeg, Png, Tiff and Wmf. These tasks allow also to resize or to crop or to concatenate or to overlay images.

- [ImagesTransformer](https://github.com/aelassas/wexflow/wiki/ImagesTransformer): This task transforms a collection of image files to a specified format. The output format can be one of the followings Bmp, Emf, Exif, Gif, Icon, Jpeg, Png, Tiff or Wmf.
- [ImagesResizer](https://github.com/aelassas/wexflow/wiki/ImagesResizer): This task resizes a collection of images.
- [ImagesCropper](https://github.com/aelassas/wexflow/wiki/ImagesCropper): This task crops a collection of images.
- [ImagesConcat](https://github.com/aelassas/wexflow/wiki/ImagesConcat): This task concatenates a collection of images.
- [ImagesOverlay](https://github.com/aelassas/wexflow/wiki/ImagesOverlay): This task overlays a collection of images.

# Audio and video tasks

These tasks allow to convert, cut or edit audio and video files through FFMEG, VLC or any other audio/video software. These tasks can also be used to perform custom operations such as generating images and thumbnails from video files. These tasks allow also to generate the most relevant technical and tag data for video and audio files.

- [MediaInfo*](https://github.com/aelassas/wexflow/wiki/MediaInfo): This task generates the most relevant technical and tag data for video and audio files and outputs the results in an XML file. The format of the output XML file is described in the documentation of the task.
- [YouTube**](https://github.com/aelassas/wexflow/wiki/YouTube): This task uploads videos to YouTube.
- [YouTubeSearch**](https://github.com/aelassas/wexflow/wiki/YouTubeSearch): This task searches for content on YouTube.
- [YouTubeListUploads**](https://github.com/aelassas/wexflow/wiki/YouTubeListUploads): This task retrieves a list of videos uploaded to a YouTube channel.
- [Vimeo](https://github.com/aelassas/wexflow/wiki/Vimeo): This task uploads videos to Vimeo.
- [VimeoListUploads](https://github.com/aelassas/wexflow/wiki/VimeoListUploads): This task retrieves a list of videos uploaded to a Vimeo channel.

The task [ProcessLauncher](https://github.com/aelassas/wexflow/wiki/ProcessLauncher) can be used along with FFMPEG, VLC or any other software in order to perform audio and video tasks.

# Email tasks

This task allows to send or fetch a collection of emails.

- [MailsSender](https://github.com/aelassas/wexflow/wiki/MailsSender): This task sends a collection of emails from XML files. The format of the input XML files is described in the documentation of the task.
- [MailsReceiver](https://github.com/aelassas/wexflow/wiki/MailsReceiver): This task fetches a collection of emails.

# Workflow tasks

- [Workflow*](https://github.com/aelassas/wexflow/wiki/Workflow): This task allows to start, suspend, resume, stop, approve or disapprove a list of workflows.
- [SubWorkflow](https://github.com/aelassas/wexflow/wiki/SubWorkflow): This task  kicks off a sub workflow.

# Social media tasks

- [Twitter](https://github.com/aelassas/wexflow/wiki/Twitter): This task sends tweets.
- [InstagramUploadImage](https://github.com/aelassas/wexflow/wiki/InstagramUploadImage): This task  uploads images to Instagram.
- [InstagramUploadVideo](https://github.com/aelassas/wexflow/wiki/InstagramUploadVideo): This task  uploads videos to Instagram.
- [Reddit**](https://github.com/aelassas/wexflow/wiki/Reddit): This task sends posts and links to Reddit.
- [RedditListPosts**](https://github.com/aelassas/wexflow/wiki/RedditListPosts): This task retrieves Reddit post history.
- [RedditListComments**](https://github.com/aelassas/wexflow/wiki/RedditListComments): This task retrieves Reddit comment history.

# Waitable tasks

- [Wait](https://github.com/aelassas/wexflow/wiki/Wait): This task waits for a specified duration of time.

# Reporting tasks

These tasks allow to generate reports in PDF format from HTML or XML or TXT files.

- [TextToPdf*](https://github.com/aelassas/wexflow/wiki/TextToPdf): This task generates PDF files from TEXT files.
- [HtmlToPdf*](https://github.com/aelassas/wexflow/wiki/HtmlToPdf): This task generates PDF files from HTML files.
- [PdfToText*](https://github.com/aelassas/wexflow/wiki/PdfToText): This task extracts TEXT from PDF files.

The task Xslt can be used to generate HTML reports from XML files. Then, the HTML reports can be transformed into PDF reports through HtmlToPdf task.

# Web tasks

These tasks allow to take screenshots from urls and to download the HTML source code from urls after the pages are rendered. These tasks allow also to uglify, minify and compress JavaScript, CSS and HTML files. These tasks allow also to extract text from HTML files. These tasks allow also to convert SCSS files to CSS files.

- [WebToScreenshot*](https://github.com/aelassas/wexflow/wiki/WebToScreenshot): This task takes screenshots from urls.
- [WebToHtml*](https://github.com/aelassas/wexflow/wiki/WebToHtml): This task retrieves HTML sources from urls.
- [UglifyJs*](https://github.com/aelassas/wexflow/wiki/UglifyJs): This task uglifys JavaScript files.
- [UglifyCss*](https://github.com/aelassas/wexflow/wiki/UglifyCss): This task compresses and minifies CSS files.
- [UglifyHtml*](https://github.com/aelassas/wexflow/wiki/UglifyHtml): This task compresses and minifies HTML files.
- [HtmlToText*](https://github.com/aelassas/wexflow/wiki/HtmlToText): This task extracts text from HTML files.
- [ScssToCss**](https://github.com/aelassas/wexflow/wiki/ScssToCss): This task converts SCSS files to CSS files.

# Script tasks

These tasks allow to execute C# and VB scripts.

- [ExecCs*](https://github.com/aelassas/wexflow/wiki/ExecCs): This task executes C# scripts.
- [ExecPython](https://github.com/aelassas/wexflow/wiki/ExecPython): This task executes Python scripts.
- [ExecVb*](https://github.com/aelassas/wexflow/wiki/ExecVb): This task executes Visual Basic scripts.

# JSON and YAML tasks

These tasks allow to convert YAML files to JSON files, JSON files to YAML files, CSV files to JSON files and CSV files to YAML files.

- [YamlToJson*](https://github.com/aelassas/wexflow/wiki/YamlToJson): This task converts YAML files to JSON files.
- [JsonToYaml*](https://github.com/aelassas/wexflow/wiki/JsonToYaml): This task converts JSON files to YAML files.
- [CsvToJson*](https://github.com/aelassas/wexflow/wiki/CsvToJson): This task converts CSV files to JSON files.
- [CsvToYaml*](https://github.com/aelassas/wexflow/wiki/CsvToYaml): This task converts CSV files to YAML files.

# Entities tasks

- [ListEntities](https://github.com/aelassas/wexflow/wiki/): This task lists all the entities loaded by the workflow tasks in the logs. This task is useful for resolving issues.

# Flowchart tasks

These tasks can be used within flowchart workflows to perform specific jobs.

- [FileExists](https://github.com/aelassas/wexflow/wiki/FileExists): This is a flowchart task that checks whether a given file exists on a file system or not.
- [FileMatch](https://github.com/aelassas/wexflow/wiki/FileMatch): This is a flowchart task that checks whether a file exists or not in a directory by using a regex pattern.
- [FileNotExist](https://github.com/aelassas/wexflow/wiki/FileNotExist): This is a flowchart task that checks whether a given file does not exist on a file system.
- [FileNotMatch](https://github.com/aelassas/wexflow/wiki/FileNotMatch): This is a flowchart task that checks whether a file does not exist in a directory by using a regex pattern.
- [Now](https://github.com/aelassas/wexflow/wiki/Now): This is a flowchart task that retrieves the current date in the specified format. This task is designed to be used in a Switch flowchart node.
- [Ping](https://github.com/aelassas/wexflow/wiki/Ping): This is a flowchart task that checks whether a server responds to a ping request or not.
- [EnvironmentVariable](https://github.com/aelassas/wexflow/wiki/EnvironmentVariable): This is a flowchart task that retrieves the value of an environment variable.
- [MessageCorrect](https://github.com/aelassas/wexflow/wiki/MessageCorrect): This is a flowchart task that checks whether a message is in the memory of the task having as key the value of the setting option checkString.
- [FolderExists](https://github.com/aelassas/wexflow/wiki/FolderExists): This is a flowchart task that checks whether a given folder exists on a file system or not.
- [FileContentMatch](https://github.com/aelassas/wexflow/wiki/FileContentMatch): This task checks whether the content of a file matches a regex pattern.

# Approval tasks

- [Approval](https://github.com/aelassas/wexflow/wiki/Approval): This task marks the current workflow as needing approval.
- [ApproveRecord](https://github.com/aelassas/wexflow/wiki/ApproveRecord): This task assigns a record to a user and launches the approval process on that record.
- [ApprovalRecordsCreator](https://github.com/aelassas/wexflow/wiki/ApprovalRecordsCreator): This task creates records from files.
- [ApprovalWorkflowsCreator](https://github.com/aelassas/wexflow/wiki/ApprovalWorkflowsCreator): This task creates approval workflows for records from shared memory and starts them. The record ids are sent from ApprovalRecordsCreator task.

# Notification tasks

- [Slack](https://github.com/aelassas/wexflow/wiki/Slack): This task sends Slack messages.

# SMS tasks

- [Twilio](https://github.com/aelassas/wexflow/wiki/Twilio): This task sends SMS messages.
