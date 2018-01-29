### **Codebeat**

Codebeat is a dynamically growing tool that covers major technologies and programming languages. It has evolved substantially within the last few months and it’s worth noting that the team is open for feedback and implementation of new features suggested by their users. However, there are still some things missing. The tool does not allow performing any security checks (perhaps a “simple” integration with Brakeman would do the job). It also does not support any open-source tools or linters (in fact, we are still using Hound) and does not support analysing CSS/SCSS.

**Pros**:

1. support for most of the languages we use (Ruby, JS, Swift, Objective-C),
1. metrics customization,
1. measuring tools with own algorithms nicely described in the docs (not just a bunch of open-source projects combined together),
1. very good support from their team,
1. small but well-documented API, which facilitates management e.g. it provides accesses to users working on selected projects (via teams),
1. unique quick wins tab,
1. `codeclimate-test-reporter` gem that integrates Codebeat with Simplecov coverage reports,
1. customer suggestions considered and implemented in the product,
1. It is a dynamically growing tool,
1. support for Kotlin and Elixir (beta). 

**Cons**:

1. still missing some things in the documentation (e.g. explanation of code duplication detection here),
1. no possible security issues check,
1. no CSS/SCSS analysis.

### **Codacy**

Codacy has an awesome UI, lots of features and it’s very flexible thanks to dozens of options. There is also a tool (in beta) which allows you to define your own patterns and implement it to be checked automatically. Frankly, it wasn’t easy to find disadvantages of this tool or any clients’ complaints. However, there is still some area for improvement and potential to growth for Codacy.

**Pros**:

1. used by big players like Paypal or Adobe,
1. great and intuitive UI,
1. the possibility to define issue-based goals to improve the codebase,
1. checking lots of security issues (like assigning strange values to private APIs which may lead to unexpected app behaviour),
1. a nice feature of browsing commits and monitoring related issues,
1. docker analysis,
1. huge flexibility thanks to disabling/enabling patterns or whole packages and even ignoring certain patterns in selected files,
1. time to fix estimation for each issue,
1. small company but growing fast, delivering fresh features frequently,
1. well-described issues with examples right below each case (no need to browse the documentation to find out why the issue actually occurred).

**Cons**:

1. Incomplete documentation in some parts  (some images are hard to read and the amount of information is insufficient sometimes),
1. unintuitive one-page charts to track code quality changes over time (it’s a new feature, maybe not fully implemented yet),
1. no `hotspots` or `quick wins`,
1. no issues searching, only a few dropdown filters.

### **CodeClimate**

CodeClimate is a well-developed and very stable solution with a great number of features. It has many advantages over its competitors and many big players recommend it as the best option. However, it lacked some crucial functionalities that we required for the Netguru code review process, so we switched to an alternative solution.

**Pros**:

1. a great number of supported languages, technologies and frameworks,
1. used by the biggest players, including Pivotal, New Relic for enterprise and Rails, jQuery for open-source,
1. very stable,
1. nice new UI,
1. well-maintained test coverage feature gem,
1. browser extensions,
1. trends charts,
1. test coverage out of the box,
1. hotspots - a `quick wins` list.

**Cons**:

1. seemingly an integrated bunch of open-source projects,
1. pricing - it seems to be the most expensive tool in this comparison,
1. still unpredictable API (in beta),
1. no support for Objective-C,
1. no distinct types for total issues number,
1. no detailed description of the issue, only a header with source code,
1. no issue searching/filtering, just a paginated list with all of them

### **Scrutinizer**

Scrutinizer doesn’t stack up well against other solutions. Actually, it seems to lack basic attributes that are necessary in code review. Analysing the code using different a Ruby version than defined in the repo is actually what disqualifies it. It shows `tests failed` even when the tests passed on CircleCI and locally. You can not reliably test the repository if you’re using a Ruby version other than the ones available through the dashboard. It shows lots of issues and errors with “parser could not interpret the code” message. Really strange for a tool that you’re supposed to pay for.

**Pros**:

1. seems to have very good API,
1. it’s actually one of the cheapest solutions if we ignore the performance,
1. automatically detects code changes in the dashboard,
1. well written documentation,
1. a feature of filtering issues by users,
1. dedicated site with current status of the services,
1. extended team management, possibility to create organizations.

**Cons**:

1. available only as predefined version (e.g. no option of running tests in 2.3.0 version),
1. dead test coverage gem (only 2 commits 3 years ago),
1. API available only when subscribed to the most expensive package,
1. unknown warnings on Regexps (e.g. treating `/` like a division instead of the beginning of the regex when no space after it),
1. not a predictable tool.

[Comparison of Automated Code Review Tools: Codebeat, Codacy, Codeclimate and Scrutinizer](https://www.netguru.co/blog/comparison-automated-code-review-tools-codebeat-codacy-codeclimate-scrutinizer)
