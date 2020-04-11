# Technologies

## Backend

REST API with [Django REST Framework](https://www.django-rest-framework.org/).

Django REST Framework is really useful when developing an API. In addition - as the frontend application is developed with [Nuxt.js](https://nuxtjs.org/) - there is no need for HTML templating.

## Frontend

Web client with [Nuxt.js](https://nuxtjs.org/), which is based on [Vue.js](https://vuejs.org/).

The advantage of Nuxt.js is that the SEO is improved « due to the fact that full contents of each page are being served by the web server before any client-side JavaScript is executed » ([Wikipedia](https://en.wikipedia.org/wiki/Nuxt.js)).

## Testing

### Backend

* CI : Github actions Django module ; it basically installs the dependencies - from requirements.txt - and then runs all the available tests. Based on [this tutorial](https://medium.com/@_gabiCavalcante/python-django-and-github-ci-cd-65f9eae7e6fa), a code analysis - linting - should be done before running the tests. [Here](https://github.com/HE-Arc/Technocrarc/blob/master/.github/workflows/master.yml) is an example from another Django project.
* CD with [Capistrano](https://capistranorb.com/)
* Unit & Regression Tests : test the new features with unit tests and make sure the previous features are not impacted with the [Testing in Django](https://docs.djangoproject.com/en/3.0/topics/testing/).

### Frontend

* CI with [Nuxt.js deployment commands](https://nuxtjs.org/guide/commands/) ; a list of commands to build the application and the assets, to start a production server and to generate the routes.
* CD with [Capistrano](https://capistranorb.com/)
* Unit & Regression Tests with [Nuxt.js development tools](https://nuxtjs.org/guide/development-tools/).
* Application performances & good practices with [Google Lighthouse](https://developers.google.com/web/tools/lighthouse/).
* Simulate user navigation with [Cypress.io](https://www.cypress.io/) (can also do unit tests).
* Ask real users to test the application and to give some feedback ; their feedback should be documented.