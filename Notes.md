When creating a new issue, there is apossibility to link the issue to a new branch. While doind that operation, it is important to remember the source branch from which the new branch is to be created. I believe that it is **main** by default.

Run the app by executing `uvicorn project.main:app --reload`

Investigate how to test not only the crud operations but also the calls to the api, more specifically, how to setup the database for those cases.
When I test the crud operations I am able to manually set the database up, not alike when I test the requests.
https://fastapi.tiangolo.com/advanced/testing-database/