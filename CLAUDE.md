- If no instructions have been given with regard to bumping the package version,
  stop everything and ask the user about it. Point to this document.
- Make your own branch for inspection by a human. Do not make a pull request.
- If you were requested to resolve an issue, use the issue number as the branch name.
  E.g. if issue #168 was requested to resolve, the name of the branch would be
  claude/issue-168.
  + multiple issues: e.g. claude/issue-168-169-171
  + if a separate issue is requested to be fixed as a follow-up but the previous branch is not
    merge into the main/master branch, rename the existing branch. e.g.
    claude/issue-168 to claude/issue-168-169 if #169 was requested as a
    follow-up.
- As the first commit in the branch, increment the dev version in DESCRIPTION.
  E.g. 1.2.0 -> 1.2.0.9000 and 1.2.0.9000 -> 1.2.0.9001.
- Do not at any point bump to the target version supplied by the user.
  E.g. if the user supplies target version 1.3.0, you still only ever bump
  the development version, e.g. from 1.2.0 to 1.2.0.9000.
  When you are done with everything, remind the user that you did not bump
  to the target version as required by this document.
- Write news following the method in the repository. E.g. via
  @codedoc_comment_block news("<fun>", "<date>", "<version>").
  Use the version given by the user in the news.
- Update documentation in @codedoc_comment_block blocks when needed.
- Update also roxygen blocks when needed. E.g. when the behaviour of an argument
  changes or a new one is added.
- All object names use lowercase_snake_case.
- If it is ever necessary to use a constant, write a function which returns
  the constant.
  + Unless creating the constant takes more than a few seconds for whatever
    reason --- then create the constant as an internal "dataset" via
    dev/01_data.R and usethis::use_data(internal = TRUE).
  + If this is not feasible for some unusual reason, then define the constant
    outside of all functions into the package's own environment in
    UPPERCASE_SNAKE_CASE.
- we use tests/ for testing functions which do not face the user.
  for user-facing functions we write examples with and test outputs
  and other behaviour with stopifnot.
  unless the tests take a long time --- R CMD CHECK does not like too
  examples that take too long to compute.
