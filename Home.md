Welcome to the Dataland wiki!

_Feel free to add the following info to a matching place in the text:_

If a user wants to view the code for the end-to-end tests in an IDE, he should first run the following gradle task:
`./gradlew :dataland-e2etests:generateBackendClient`.
Only then zjr client APIs will be generated, which are necessary for the end-to-end-tests to access the backend.

# Architecture
[General architecture patterns](General-architecture-patterns)

# Testing
[CI Testing patterns](CI-Testing-patterns)