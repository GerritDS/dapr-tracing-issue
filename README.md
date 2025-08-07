# Dapr Tracing Issue Reproduction Repository

## Issue
When running with default dapr init settings and ASP.NET Core (on .NET 9), traces for cross app calls don't appear in Zipkin by default. Only after adding manual OpenTelemetry forwarding to Zipkin we can see the full trace for incoming calls.

## Environment
OS: Windows 11 Business, version 10.0.26100
Processor: Intel Core Ultra 7 165u
RAM: 64 GB

Dapr CLI version: 1.15.1
Runtime Version: 1.15.9
Docker Desktop Version: 4.43.2

## Reproduction Path
Run a local Dapr installation by executing `dapr init` from the command line.

Open the three projects included with Visual Studio:
	- FileUploadFrontend: run the `http`  launch profile.
	- API: run the `dapr` launch profile.
	- Worker: run the `dapr` launch profile.

Navigate to http://localhost:5005.
Upload any .pdf file in the UI.

Navigate to Zipkin (http://localhost:9411 by default), see how none of the cross application calls show up in Zipkin.

Uncomment lines 43-48 in `Program.cs` within the API project.
Restart the API.
Upload a file again, and see how we see the full trace appear in Zipkin.