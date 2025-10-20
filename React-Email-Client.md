# Intro

[`ReactEmailClient.java`](https://github.com/tahminator/codebloom/blob/main/src/main/java/com/patina/codebloom/common/email/client/ReactEmailClient.java) is the wrapper that allows the backend to use React Email templates. 

> [!NOTE]
> Find [`ReactEmailClientImpl.java`](https://github.com/tahminator/codebloom/blob/main/src/main/java/com/patina/codebloom/common/email/client/ReactEmailClientImpl.java) here

# Implementation

1. `ReactEmailClient` will load the classpath HTML resource into a string. 

1. This will then be passed into `JSoup` so we can use DOM operations to insert our variables into the template.

1. Once complete, we will then return the modified template back as a string.