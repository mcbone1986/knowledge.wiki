Here is a quick start guide to getting Cypress + Cucumber working quickly on whatever repo needs it.  

`npm i -D cypress-cucumber-preprocessor`

## package.json

`    "scripts": {
        "test": "npx cypress open",
        "test:ci": "npx cypress run --spec **/*.features",
        "test:tags": "npx cypress-tags run -e TAGS=$TAGS"
    },
  "cypress-cucumber-preprocessor": {
    "nonGlobalStepDefinitions": true,
    "stepDefinitions": "tests/e2e/specs",
    "commonPath": "tests/e2e/common",
    "cucumberJson": {
      "generate": true,
      "outputFolder": "tests/e2e/cucumber-json",
      "filePrefix": "",
      "fileSuffix": ".cucumber"
    }
  }
`

## cypress.json
`{
    "baseUrl": "http://localhost:8080",
    "chromeWebSecurity": false,
    "testFiles": "**/*.{feature,features}"
}`

cypress/plugins/index.js
