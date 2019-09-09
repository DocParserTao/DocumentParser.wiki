# Introduction
This wiki details the list of the programming stack (libraries, frameworks, build tools etc) to be used for building the TAPP 2.0. In addition it also lists example projects, references and the dev environment setup details.

# Front End

## UI Framework

The popular web frameworks out there are - Angular, React and VueJs.

While React is a library both Angular and VueJs are full fledged frameworks. For React to be a framework, it needs to be couple with few other libraries like Reduxjs. Angular and React are the most popular, backed by gaints like Google and Facebook and have lot of community support, where as Vuejs is the new kid on the block. Vuejs has been designed to take the best of both Angular (framework capabilities) and React (Virtual DOM) and is slowly growing in numbers. Following are few references that one can go through to understand the comparison between all of them in detail:

1. https://medium.com/@TechMagic/reactjs-vs-angular5-vs-vue-js-what-to-choose-in-2018-b91e028fa91d
2. https://dzone.com/articles/react-vs-angular-vs-vuejs-a-complete-comparison-gu
3. https://jsreport.io/the-future-of-javascript-frameworks-looks-very-fast/
4. https://medium.com/@ajmeyghani/javascript-frameworks-performance-comparison-c566d19ab65b

We would recommend **Angular/Vuejs** for the following reasons:

1. Significant lesser learning curve compared to React when coming from the jQuery world since it follows JS within HTML approach.
2. Being a framework it enforces lot of conventions, which ensures standards across all developers. Essentially ensures that code is maintainable.
3. Performance is marginally slower compared to React, but is not noticeable/significant to naked eye and on a desktop.

Vuejs would be lighter, simpler and marginally faster than Angular, but Angular edges out Vuejs with its large community of developers and supporters.

----

## Other Frameworks

### 1. Theming Framework - Bootstrap

Bootstrap has consistently been one of the biggest CSS Frameworks there is. It is often de facto framework, especially for Web Developers. The other framework to consider is Semantic UI. Semantic UI takes a unique approach that focuses on writing "human-friendly HTML". In other words, classes are named as closely as possible to how a person would speak. This makes writing HTML intuitive especially for newer developers. However the large ecosystem for bootstrap seals the deal for us.

**References**
1. https://scotch.io/bar-talk/6-popular-css-frameworks-to-use-in-2019
2. https://geekflare.com/best-css-frameworks/

### 2. Test Framework - Jasmine and Karma

Jasmine is universally known as the testing framework that is officially recommended by Angular for developers to use. Karma with over 10,000 ⭐️on github is a kind of general use case javascript testing framework. It is framework agnostic so you can describe your tests with Jasmine, Mocha or write a simple adapter for any framework you like.

**References**
1. https://blog.bitsrc.io/top-javascript-testing-frameworks-in-demand-for-2019-90c76e7777e9

### 3. Web Framework - ExpressJS

Defacto standard. The 'E' of the MEAN stack denotes express js. Express is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications. With a myriad of HTTP utility methods and middleware at your disposal, creating a robust API is quick and easy. The other alternative is "Fastify" which is very minimalistic and performant than ExpressJS

**References**
1. https://medium.com/sharenowtech/there-are-expressjs-alternatives-590d14c58c1c

### 4. Build - Gulp and Webpack

# Back End

As discussed, we have decided to go with **python** as the programming language for the backend for the following reasons:

1. It is inline with the architecture principle "ML Centric approach"
2. Bulk of the backend will consist of ML engine where python is used extensively
3. One programming language keeps it simpler where the developers can be moved across various components of the backend.

Following are the proposed python libraries/frameworks to be used to build the micro-services

### 1. API - Flask

The other alternatives considered are Django. Django is a full-stack web framework, whereas Flask is a micro and lightweight web framework. The features provided by Django help developers to build large and complex web applications. On the other hand, Flask accelerates development of simple web applications by providing the required functionality. Also Flask is preferred for micro services run in container services like Kubernetes, Docker Swarm for being lightweight with very minimal foot print.

**References**
1. https://www.codementor.io/garethdwyer/flask-vs-django-why-flask-might-be-better-4xs7mdf8v
2. https://www.educba.com/django-vs-flask/ <br/><br/> https://medium.com/idealo-tech-blog/falcon-vs-flask-which-one-to-pick-to-create-a-scalable-deep-learning-rest-api-adef647ebdec

### 2. Test Framework - unittest

Built-in to the Python library. Alternatives to it is py.test.

**References**
1. https://www.patricksoftwareblog.com/unit-testing-a-flask-application/
2. https://wiki.python.org/moin/PythonTestingToolsTaxonomy

## Example Projects/References
1. Running Flask on Kubernetes
    1. https://testdriven.io/blog/running-flask-on-kubernetes/
    2. https://github.com/testdrivenio/flask-vue-kubernetes
2. Using Python, Flask and Angular to build modern web applications - https://auth0.com/blog/using-python-flask-and-angular-to-build-modern-apps-part-1/
3. Testing flask applications
    1. https://flask.palletsprojects.com/en/1.0.x/testing/
    2. https://github.com/pallets/flask/tree/1.0.4/examples/tutorial
4. Example flask app using unittest framework - https://gitlab.com/patkennedy79/flask_recipe_app





# Dev Environment

| Type | Recommended Tool |
|------|------------------|
| Git  | SourceTree       |
| IDE for python | Visual Studio Code & Spyder   |
| IDE for Javascript  | Visual Studio Code  |
| VS Code Extensions| <ol><li>**Prettier** - For code formatting</li><li>** ESLint** - For code linting</li><li>** ESLint** VS Code debugger - For debugging</li></ol> |
| REST Client | Postman |
