### Method Chaining - a common syntax for invoking multiple method calls in object-oriented programming. Each method returns an object. Calls are chained together in a single statement without requiring variables to store intermediate results.

## antMatcher 
* Allows configuring the HttpSecurity to only be invoked when matching the provided ant pattern.

#### Ant Pattern Matcher
PathMatcher implementation for Ant-style path patterns.
Part of this mapping code has been kindly borrowed from Apache Ant.
```console
The mapping matches URLs using the following rules:
? matches one character
* matches zero or more characters
** matches zero or more directories in a path
{spring:[a-z]+} matches the regexp [a-z]+ as a path variable named "spring"
```
## authorizeRequests

The most basic example is to configure all URLs to require the role "ROLE_USER". The configuration below requires authentication to every URL and will grant access to both the user "admin" and "user".
```java
@Override
        protected void configure(HttpSecurity http) throws Exception {
                http.authorizeRequests().antMatchers("/admin/**").hasRole("ADMIN")
                                .antMatchers("/**").hasRole("USER").and().formLogin();
        }
```
Note that the matchers are considered in order. Therefore, the following is invalid because the first matcher matches every request and will never get to the second mapping:
```java
 http.authorizeRequests().antMatchers("/**").hasRole("USER").antMatchers("/admin/**").hasRole("ADMIN")
```
 
## httpBasic
Configures HTTP Basic authentication. HTTP Basic authentication (BA) implementation is the simplest technique for enforcing access controls to web resources because it does not require cookies, session identifiers, or login pages; rather, HTTP Basic authentication uses standard fields in the HTTP header, removing the need for handshakes.

```java
http.authorizeRequests().antMatchers("/**").hasRole("USER").and().httpBasic();
```
## formLogin
Specifies to support form based authentication. If loginPage(String) is not specified a default login page will be generated.



Source: https://docs.spring.io/spring-security/site/docs/4.2.4.RELEASE/apidocs/org/springframework/security/config/annotation/web/builders/HttpSecurity.html