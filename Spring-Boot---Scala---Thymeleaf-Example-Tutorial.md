In this tutorial, you will learn how to develop a simple web application using Spring Boot and Scala. 

Scala is one of the most popular JVM-based programming languages. It mixes functional programming and object-oriented programming idioms into a single language.

# 1. Creating Spring Boot Project

Spring Initializer (http://start.spring.io) doesn’t provide support for Scala yet, but you can create
Spring Boot applications using the Scala programming language by configuring appropriate plugins based
on the build tool you are using.
You can develop Spring Boot applications using the Scala programming language. If you want to use Maven as a build tool, you can use scala-maven-plugin to compile your Scala code. You can place the main Scala code in src/main/scala and the test Scala code in the src/test/scala folder.

Add the Web,Spring Data JPA, Thymeleaf, and H2 starter dependencies.