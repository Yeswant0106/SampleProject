# Java backend exercises

[![Java lab builds](https://github.com/Yeswant0106/spring-hibernate-backend/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Yeswant0106/spring-hibernate-backend/actions/workflows/ci.yml)

Java coursework covering Hibernate, Spring and REST APIs.

## Lab index

- [Skill 01 Git](Skill-01-Git/)
- [Skill 02 Hibernate CRUD](Skill-02-Hibernate-CRUD/)
- [Skill 03 HQL](Skill-03-HQL/)
- [Skill 04 Spring DI](Skill-04-Spring-DI/)
- [Skill 05 Autowiring](Skill-05-Autowiring/)
- [Skill 06 Spring MVC](Skill-06-Spring-MVC/)
- [Skill 07 RestAPI](Skill-07-RestAPI/)
- [Skill 08 SpringBoot](Skill-08-SpringBoot/)

## Start with the product API

Open Skill-08-SpringBoot and review its Maven configuration. Set SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and DB_PASSWORD for a local database. Run the following with Maven and a compatible JDK.

~~~sh
cd Skill-08-SpringBoot
mvn spring-boot:run
~~~

Use GET /products/sorted to inspect the sorted product list. The Hibernate labs also read DB_PASSWORD from the environment.
