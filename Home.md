<!--
<p align="center">
  <img src="https://wexflow.github.io/content/wexflow.drawio.png" alt="" />
</p>
-->

Wexflow is a cross-platform workflow automation engine designed to streamline and automate recurring tasks. It comes with a powerful workflow server, a modern admin panel for managing workflows, and supports both sequential and flowchart-based workflows.

With over 100 built-in activities, Wexflow supports a wide range of tasks out of the box—from file operations and system processes to scripting, networking, and more. You can also extend its capabilities by creating custom activities or integrating with external systems via the Wexflow API.

Wexflow targets both developers and technical users who need automation (file ops, tasks, scheduling, alerts, etc.). Wexflow is more like a task automation and scheduling platform. It focuses on automating technical jobs like moving or uploading files, sending emails, running scripts, or scheduling batch processes. It's great when you want to automate system tasks easily without writing much code. For more complex scenarios, you can create your own custom activities, install them, and use them within Wexflow to extend its capabilities.

Use the sidebar to browse installation guides, configuration options, and more.

## Features

### Workflow Engine
* Cross-platform workflow server
* Supports sequential, flowchart, and approval workflows
* Cron-based scheduling
* 100+ built-in activities
* 6+ database engines supported
* Extensible architecture for custom activities
* [Push Notifications via SSE](https://github.com/aelassas/wexflow/wiki/Workflow-Notifications-via-SSE): Get real-time workflow job updates without polling
* Asynchronous workflow execution for improved concurrency and performance

### UI & Visualization
* Powerful web dashboard
* Visual workflow designer with drag & drop interface
* Real-time workflow statistics and monitoring
* Extensive logging for transparency and debugging

### Multi-Platform Support
* Native Android app
* Responsive web interface

### Internationalization & APIs
* Multiple language support (English, French, Danish)
* RESTful API for integration with external systems
* [REST API Clients](https://github.com/aelassas/wexflow/wiki/RESTful-API#sample-clients): Official examples for popular languages (C#, JS, PHP, Python, Go, Rust, Ruby, Java, C++)
* Extensible with Custom Activities via NuGet

### Security & Performance
* [Secure against XSS, XST, CSRF, and MITM](https://github.com/aelassas/wexflow/wiki/Wexflow-Security)
* Docker support for easy deployment
* Error monitoring

### Deployment & Compatibility
* Runs on macOS, Linux, Windows, and Docker

<!--
Here are some real life use cases:

* Orchestration engine
* Batch recording live video feeds
* Batch transcoding audio and video files
* Batch uploading videos to YouTube
* Automatically send tweets
* Automatically send SMS messages
* Batch encrypting and decrypting large files
* Batch converting, resizing and cropping images
* Creating and sending reports and invoices by email
* Connecting systems and applications
* Batch downloading files over FTP/FTPS/SFTP/HTTP/Torrent
* Batch uploading files over FTP/FTPS/SFTP
* Database administration and maintenance
* Synchronizing the content of local or remote directories
-->