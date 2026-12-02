# Contributing to Lynx

First off, thank you for considering contributing to Lynx!
We welcome you to join Lynx Authors and become a member.
It's people like you who make this project great.

## How Can I Contribute?

### Reporting Bugs

If you find a bug, please open an issue with the following details:

- A clear and descriptive title for the issue.
- A description of the steps to reproduce the issue.
- Any additional information or screenshots that might help us understand the issue better.

### Suggesting Enhancements

We’re always open to new ideas! If you have a suggestion, please:

- Use the “Feature Request” issue template or create a new issue.
- Describe the enhancement you’d like and explain why it would be useful.

### Your First Code Contribution

Unsure where to start? You can find beginner-friendly issues using the “good first issue” label.
Working on these issues helps you get familiar with the codebase before tackling more complex problems.

For Android arm64 native hot-reload development, run the following command
from the Lynx repository root to fetch Nekomata into `third_party/nekomata`.

```sh
tools/hab sync . --target nekomata --target-only
```

The source revision is pinned in `dependencies/revision.py`.

### Pull Requests

When you’re ready to make a code change, please create a Pull Request:

1. Fork the repository and clone it to your local machine.
2. Create a new branch: `git checkout -b name-of-your-branch`.
3. Make your changes.
4. Once you have finished the necessary tests and verifications locally,
   commit the changes with a commit message in the following format (some parts are optional):
   ```
   [Label] Title of the commit message (one line)

   Summary of change:
   Longer description of change addressing as appropriate: why the change
   is made, context if it is part of many changes, description of previous
   behavior and newly introduced differences, etc.

   Long lines should be wrapped to 72 columns for easier log message
   viewing in terminals.

   issue: #xxx
   doc: https://xxxxxxxx
   TEST: Test cases
   ```
   Some parts in the message template are required, while others are optional.
   We use the labels `[Required]` and `[Optional]` to differentiate them in the detailed explanation below:
    - **[Required]** The first line of the commit message should be the title, summarizing the changes (the title must
      be on a separate line).
    - **[Required]** The title must start with at least one label, and the first label must be one of the following:
      `Feature`, `BugFix`, `Refactor`, `Optimize`, `Infra`, `Testing`, `Doc`. The format should be: `[Label]`, e.g.,
      `[BugFix]`, `[Feature]`, `[BugFix][Tools]` (there must be at least one space between the label(s) and the title
      content, and the title must not be empty).
      >
      > Which label should I use? Here are the explanations for them:
      > - **`[Feature]`**: New features, new functions, or changes to existing features and functions. For example:
      >   - `[Feature] Add new API for data binding` Add a new API for data binding
      >   - `[Feature] Add service for light sensors` Add a service for light sensors
      >   - `[Feature][Log] Support async event report` Support asynchronous event reporting
      > - **`[BugFix]`**: Fixes for functional defects, performance anomalies, and problems in developer tools, etc.
      For example:
      >   - `[BugFix] Fix exception when playing audio` Fix the exception when playing audio
      >   - `[BugFix] Fix leaks in xxx` Fix the memory leak problem in xxx
      >   - `[BugFix][DevTool] Fix data error in DevTool` Fix the data error in the debug tool
      > - **`[Refactor]`**: The overall refactoring of a module or function (mainly refers to large-scale code rewriting
      or architecture optimization; small-scale refactoring can be classified as Optimize). For example:
      >   - `[Refactor][Memory] Memory management in xxxx` Refactor the memory management of the xxx module
      >   - `[Refactor][TestBench] XX module in TestBench` Refactor the xxx module in the TestBench
      > - **`[Optimize]`**: Small-scale optimization of a certain feature or indicator,
      such as performance optimization, memory optimization, etc. For example:
      >   - `[Optimize][Performance] Jank when scrolling in xxxx` Optimization of the smoothness when scrolling in xxxx
      > - **`[Infra]`**: Changes related to the compilation framework, CQ configuration, basic tools, etc. For example:
      >   - `[Infra][Compile] Use -Oz compile params in xxx` Use -Oz compilation parameters
      > - **`[Testing]`**: Modifications related to test cases and test frameworks. For example:
      >   - `[Testing][Android] Fix xxx test case for Android` Fix a test case for Android
      >   - `[Testing] Optimize test process` Optimize the process of a certain test framework
      >
      >
      > Modifications only involving test cases, even if it is a `BugFix`, should be classified as `Testing`.
      If both `Feature` code and related test cases are submitted in the same patch,
      it should be classified as `Feature`.
    - **[Required]** The section following the title should be the summary, providing a detailed description of the
      changes (there must be a blank line between the title and the summary).
    - **[Optional]** The commit can be linked to an issue, and the issue ID needs to appear in the format
      `issue: #xxx`.
    - **[Optional]** The commit can be linked to a document. If you labeled your changes as `Feature` or `Refactor`,
      this is required. The format of a doc link should be like this: `doc: https://xxxxxxx`
    - **[Optional]** The commit can be linked to tests (unit tests, UI tests). You can write the case names in the
      format: `TEST: test_case_1, test_case_2`
      <br>
      We have set up a CI workflow to ensure that the commit message meets our formatting requirements.
      So please make sure your message is well formatted before starting the Pull Request process.
5. Push the changes to your remote branch and start a Pull Request.
   > We encourage the submission of small patches and only accept PRs that contain a single commit. Therefore, please
   split your PR into separate ones if it contains multiple commits, or squash them into a single commit if there are
   not too many changes.
   > The CI workflow will reject any PR that contains more than one commit.
6. Make sure that your Pull Request adheres to the style guide and is properly documented.

### AI-Assisted Contributions

Lynx welcomes AI-assisted contributions. AI tools can help more people participate in open source, but every
contribution must meet the same quality bar regardless of how it was produced.

If an AI tool played a substantial role in producing the content you submit, please disclose it in the Pull Request
description and add an `Assisted-by: <tool name>` trailer to the relevant commit message. For example:
`Assisted-by: GitHub Copilot`.

You remain responsible for everything you submit. Before opening a Pull Request, make sure you can explain the change,
why it is correct, how it fits the project, and what testing you performed. Review discussion should be based on your
own understanding of the change. If reviewers ask questions, answer from that understanding rather than by re-prompting
an AI tool.

By submitting a contribution, you confirm that you have the right to license it under the project's license. This is
true whether the work was written by hand or with AI assistance. Please review AI-assisted code for licensing,
copyright, attribution, and security issues, just as you would review code from any unfamiliar source. Do not submit
AI-generated output if you are unsure that you have the rights needed to contribute it.

Maintainers will review AI-assisted contributions by the same standards as other contributions. They may close Pull
Requests that are not adequately tested, are difficult for the submitter to explain, or require maintainers to rewrite
the change before it can be reviewed.

## Verifying and Reviewing Pull Requests

A Pull Request needs to be verified by the CI workflows and reviewed by the Lynx authors before being merged.

Once you submit a Pull Request, you can invite the contributors of the repository to review your changes.
If you have no idea whom to invite to review your changes,
the GitHub branch protection rules and `git blame` are the right places to start.

While any contributor can review your changes, at least one of the authors from
[default reviewers](./DEFAULT_REVIEWERS) should be on the reviewer list.
Default reviewers can help trigger the CI workflow run to verify the changes
(if this is your first PR for Lynx, you'll see a pending approval on the PR discussion area after you submit the PR)
and then start the landing process.

> The workflow run needs to be triggered by default reviewers so they can ensure the new changes
  will not introduce any risks.

Typically, a Pull Request will be reviewed **within one week**.
The landing process will be triggered manually if the changes pass all CI checks and are ready to be merged.

### Static Code Analysis Tasks
CI tasks include static code analysis, unit testing, building, etc. You can run static code analysis tasks:
```
source tools/envsetup.sh
tools/hab sync . -f
git lynx check
```

The table below shows the specific tasks performed by `git lynx check`:

| Task Name             | Description                                                                                           |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| `coding-style`        | Check the coding style of files                                                                       |
| `commit-message`      | Check the format of commit message                                                                    |
| `cpplint`             | Check your C++ code for style violations and potential errors                                         |
| `java-lint`           | Check your Java code for style violations and potential errors                                        |
| `android-check-style` | Check the import style of Android code                                                                |
| `file-type`           | Check whether there are any binary files (We do not recommend storing binary files in the repository) |
| `api-check`           | Check changes to public APIs and update the corresponding API files as needed                         |

These tasks can also be executed individually via commands, for example, the `api-check` task can be run with `git lynx check --checkers=api-check`.

The specific programming languages and tools supported by `coding-style` task:

| Language               | Supported | Formatting Tool |
| ---------------------- | --------- | --------------- |
| C,C++,Objective-C,Java | ✅         | clang-format    |
| TypeScript             | ✅         | prettier        |
| GN                     | ✅         | gn              |

## Landing Pull Requests

To make sure that new changes won't break the additional tests,
all Pull Requests need to be landed by a self-hosted CI system.
When a Pull Request is ready to be merged, default reviewers will comment the command `/land` on the PR.
Then the CI system will start the landing process running full tests.
Please be patient, as that could take a while.

If a failure occurs during the landing process, we have two approaches to handle different situations:

- If a change that breaks the tests is reasonable, the default reviewers will fix them in the self-hosted codebase
  and restart the failed process. In this situation, the PR author needs to do nothing except wait for it to be merged.
- If the changes are found to have bugs during testing, the person who started the landing process is responsible for
  providing feedback on the issue and relevant information to the author of the PR. Once the bugs are fixed, the author
  can restart from verifying and reviewing the PR and then wait for someone to reland it.

When your changes pass all checks in the self-hosted CI system, the PR will be merged automatically.

## Code Style

Our project adheres to the coding style guidelines provided by Google.
You can find the detailed guidelines here: [Google's Style Guides](https://google.github.io/styleguide/).

Following these style guides helps ensure that our code is consistent, clear, and of high quality.
Please make sure to familiarize yourself with these guidelines of C++, Java, Objective-C,
and Python before contributing to the project.

We provide a convenient tool called `git lynx` that can automatically format your code when coding style checks fail. Note that it will only check changes that have been committed.
```
git lynx format
```

Special thanks to Google for making these comprehensive style guides available for developers!

## Testing

Make sure your changes are covered by tests, if applicable.
Run the existing tests to ensure everything works as expected:

- [Unit Tests](testing/README_UT.md)

## Code of Conduct

Please note that all participants in this project are expected to uphold our [Code of Conduct](CODE_OF_CONDUCT.md).
By participating, you agree to abide by its terms.

We're excited to see your contributions! Thank you!
