`NOTE:` This does not require a GCP billing account as `DialogFlow ES` is used

1. Create a [Google DialogFlow](https://cloud.google.com/dialogflow) agent and enable `Beta Features` from Settings -> General
2. Create a `text document` for each of these projects
3. Create a new agent, add separate `knowledge bases` for separate projects (For each project that you have configured in the backend database from Slack using `/addproject`)
   - In each `knowledge base`, add a `document` as shown below: (Configure `DATA SOURCE` as per your preference)
![image](https://github.com/mdgspace/echofy/assets/92792271/0171112c-56f5-4158-89cb-c972c7fc65de)
4. Create a service account on your [GCP console](https://console.cloud.google.com/) with the permissions:
   1. `dialogflow.knowledgeBases.list`
   2. `dialogflow.sessions.detectIntent`
5. Create a `key` for the service account and place it in the `backend/` directory of the project. (Path specified in the `.env` files is relative to backend directory only)