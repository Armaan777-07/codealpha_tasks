 Task 2: Jenkins Remoting Project

 Objective
Set up Jenkins Remoting to connect a remote Jenkins agent and execute jobs on it.

---

 Tools Used
- Jenkins
- Java JDK 17
- Windows OS

---

 Steps Performed

1. Installed Jenkins
- Installed Jenkins on Windows machine
- Accessed Jenkins on http://localhost:8080

 2. Created Jenkins Agent
- Navigated to:
  Manage Jenkins → Nodes → New Node
- Created agent named `agent-1`
- Set:
  - Remote root directory: C:\jenkins-agent
  - Launch method: Launch agent via Java WebSocket

3. Connected Agent
- Downloaded `agent.jar`
- Ran agent using:
```bash
java -jar agent.jar -url http://localhost:8080 -secret <SECRET> -name agent-1 -webSocket -workDir "C:\jenkins-agent"
