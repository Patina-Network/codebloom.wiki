# Overview

Codebloom has a hand-rolled error reporter that will report certain logs and errors to Discord channels in our private Discord guild. 

# Implementation Detail

- [`Reporter.java`](https://github.com/tahminator/codebloom/blob/main/src/main/java/com/patina/codebloom/common/reporter/Reporter.java) is the abstracted reporter class that exposes the following methods:
    - [`.log`](https://github.com/tahminator/codebloom/blob/main/src/main/java/com/patina/codebloom/common/reporter/Reporter.java#L73-L100) is used for non-errors that need to be reported back to the server. We mainly use this for tracking odd behaviors or suspicious activity that may not be an error.
    - [`.error`](https://github.com/tahminator/codebloom/blob/main/src/main/java/com/patina/codebloom/common/reporter/Reporter.java#L44-L71) is used to report any errors back to the server. We use this to raise an indicator to the dev team that something is wrong when it likely shouldn't be. We have logic that will automatically call `.error` on any exceptions thrown from a controller or task scheduler (background service).

# Examples

[Link to example](https://github.com/tahminator/codebloom/blob/main/src/main/java/com/patina/codebloom/scheduled/auth/LeetcodeAuthStealer.java#L244-L259)
```java
    public synchronized String getCsrf() {
        if (csrf == null && !reported) {
            reported = true;
            reporter.log(Report.builder()
                            .environments(env.getActiveProfiles())
                            .location(Location.BACKEND)
                            .data("CSRF token is missing inside of LeetcodeAuthStealer. This may be something to look into.")
                            .build());
        }

        return csrf;
    }
```

[Link to example](https://github.com/tahminator/codebloom/blob/main/src/main/java/com/patina/codebloom/scheduled/auth/LeetcodeAuthStealer.java#L244-L259)
```java
    public synchronized String getCsrf() {
        if (csrf == null && !reported) {
            reported = true;
            reporter.log(Report.builder()
                            .environments(env.getActiveProfiles())
                            .location(Location.BACKEND)
                            .data("CSRF token is missing inside of LeetcodeAuthStealer. This may be something to look into.")
                            .build());
        }

        return csrf;
    }
```