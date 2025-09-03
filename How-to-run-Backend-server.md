1. clone the matéchai

2. add the secret files `backend/matechai/src/main/resources/application-secret.properties`

3. run the neo4j database
`docker run --name neo4j -p 7474:7474 -p 7687:7687 -v /user_location/matcha/database:/data -d neo4j`

4. run the backend server
