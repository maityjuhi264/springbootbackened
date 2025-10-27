# Getting Started

### Reference Documentation
For further reference, please consider the following sections:

* [Official Apache Maven documentation](https://maven.apache.org/guides/index.html)
* [Spring Boot Maven Plugin Reference Guide](https://docs.spring.io/spring-boot/3.5.6/maven-plugin)
* [Create an OCI image](https://docs.spring.io/spring-boot/3.5.6/maven-plugin/build-image.html)
* [Spring Web](https://docs.spring.io/spring-boot/3.5.6/reference/web/servlet.html)
* [Spring Data JPA](https://docs.spring.io/spring-boot/3.5.6/reference/data/sql.html#data.sql.jpa-and-spring-data)
* [Spring Boot DevTools](https://docs.spring.io/spring-boot/3.5.6/reference/using/devtools.html)
* [Spring Security](https://docs.spring.io/spring-boot/3.5.6/reference/web/spring-security.html)

### Guides
The following guides illustrate how to use some features concretely:

* [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
* [Serving Web Content with Spring MVC](https://spring.io/guides/gs/serving-web-content/)
* [Building REST services with Spring](https://spring.io/guides/tutorials/rest/)
* [Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa/)
* [Accessing data with MySQL](https://spring.io/guides/gs/accessing-data-mysql/)
* [Securing a Web Application](https://spring.io/guides/gs/securing-web/)
* [Spring Boot and OAuth2](https://spring.io/guides/tutorials/spring-boot-oauth2/)
* [Authenticating a User with LDAP](https://spring.io/guides/gs/authenticating-ldap/)

### Maven Parent overrides

Due to Maven's design, elements are inherited from the parent POM to the project POM.
While most of the inheritance is fine, it also inherits unwanted elements like `<license>` and `<developers>` from the parent.
To prevent this, the project POM contains empty overrides for these elements.
If you manually switch to a different parent and actually want the inheritance, you need to remove those overrides.


## Java 21 upgrade and build instructions

This project was upgraded to target Java 21. Follow these steps to set up your environment and build.

1) Install JDK 21

- Recommended (winget):
	winget install --id Eclipse.Adoptium.Temurin.21.JDK -e --accept-package-agreements --accept-source-agreements

- Or download from Adoptium: https://adoptium.net/ and install the Windows MSI for OpenJDK 21 (x64).

2) Verify Java 21 is active

Open a new PowerShell and run:

	java -version

You should see Java version 21.

3) Build with the Maven wrapper

From the project root (where mvnw is):

	.\\mvnw -DskipTests clean package

If your system has multiple JDKs and you want to use a specific one for Maven, either set JAVA_HOME in your shell or use the Maven Toolchains example below.

4) Toolchains (optional)

You can create a `toolchains.xml` under `.mvn` to point Maven to a specific JDK installation on your machine. Example provided in `.mvn/toolchains.xml`.

5) If the build fails

- Paste the full `mvn` output here and I will help fix any dependency or code issues.

6) Notes

- The project POM was updated to set `<java.version>21</java.version>` and to configure `maven-compiler-plugin` with `<release>${java.version}</release>`.
- Lombok version was pinned to `1.18.26` for annotation processing.

