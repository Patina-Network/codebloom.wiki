- [Intro](#intro)
- [Implementation](#implementation)
- [Examples](#examples)

# Intro

[`ReactEmailClient.java`](https://github.com/tahminator/codebloom/blob/main/src/main/java/org/patinanetwork/codebloom/common/email/template/ReactEmailClient.java) is the wrapper that allows the backend to use React Email templates. 

> [!NOTE]
> Find [`ReactEmailClientImpl.java`](https://github.com/tahminator/codebloom/blob/main/src/main/java/org/patinanetwork/codebloom/common/email/template/ReactEmailClientImpl.java) here

# Implementation

1. `ReactEmailClient` will load the classpath HTML resource into a string. 

1. This will then be passed into `JSoup` so we can use DOM operations to insert our variables into the template.

1. Once complete, we will then return the modified template back as a string.

# Examples

- [`ReactEmailClientTest.java`](https://github.com/tahminator/codebloom/blob/main/src/test/java/org/patinanetwork/codebloom/reactEmail/ReactEmailClientTest.java)
- [`AuthController.java`](https://github.com/tahminator/codebloom/blob/main/src/main/java/org/patinanetwork/codebloom/api/auth/AuthController.java#L122-L168) where the school email template is used to send school verification emails