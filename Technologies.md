# Technologies

## Backend

REST API with [Django](https://www.djangoproject.com/).

## Frontend

Web client with [Nuxt.js](https://nuxtjs.org/), which is based on [Vue.js](https://vuejs.org/).

The advantage of Nuxt.js is that the SEO is improved « due to the fact that full contents of each page are being served by the web server before any client-side JavaScript is executed » ([Wikipedia](https://en.wikipedia.org/wiki/Nuxt.js)).

## Testing

### Backend

* CI : Github actions Django module ; it basically installs the dependencies - from requirements.txt - and then runs all the available tests. Based on [this tutorial](https://medium.com/@_gabiCavalcante/python-django-and-github-ci-cd-65f9eae7e6fa), a code analysis - linting - should be done before running the tests. [Here](https://github.com/HE-Arc/Technocrarc/blob/add-ci/.github/workflows/master.yml) is an example from another Django project.
* Unit Tests & Regression Tests : test the new features with unit tests and make sure the previous features are not impacted with the [Testing in Django](https://docs.djangoproject.com/en/3.0/topics/testing/).

### Frontend

CI with [Cypress](https://www.cypress.io/).