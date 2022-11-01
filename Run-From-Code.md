To run Wexflow from code on Windows, proceed as follows:

- Clone the source down to your machine:
  ```
  git clone https://github.com/aelassas/wexflow.git
  ```
- Install Visual Studio.
- **.NET**: Copy the folders "Wexflow" and "WexflowTesting" in C:\\. You can download them from [here](https://github.com/aelassas/wexflow/releases/latest).
- **.NET Core**: Copy the folders "Wexflow-dotnet-core" and "WexflowTesting" in C:\\. You can download them from [here](https://github.com/aelassas/wexflow/releases/latest).
- If you installed Wexflow, Make sure that Wexflow Windows Service is stopped.
- Restore nuget packages through the following command:
  ```
  nuget restore Wexflow.sln
  ```
- Open Wexflow.sln in Visual Studio.
- Make sure that Wexflow.Server is set as a startup project.
- Debug the project Wexflow.Server to start Wexflow Server in debug mode.
- Debug the project Wexflow.Clients.Manager to start Wexflow Manager in debug mode or open the backend and trigger your workflows from there.