# 1 {.unlisted .unnumbered}

## About pull request review
Everybody benefits from code and content review: The reviewer, the reviewee and whoever comes to look at the reviewed code and content later!

To quote [Parker 2017](https://peerj.com/preprints/3210v1/):

> Code review will not guarantee an accurate analysis, but it’s one of the most reliable ways of establishing one that is more accurate than before.

### The mechanics of review:

1. A problem is identified
2. An [issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues) is filed that describes that problem
3. A writer files a [pull request](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) that contains changes that addresses the problem.
4. A reviewer [reviews the changes](https://docs.github.com/en/github/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews) on that pull request.
5. The reviewer [reviews and recommends edits](https://docs.github.com/en/github/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request) to those changes or accepts them as is.
6. The writer [incorporates those changes](https://docs.github.com/en/github/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/incorporating-feedback-in-your-pull-request) as best they can.
7. (Steps 4-6) with comments between the are repeated until the reviewer and writer accept the changes.
8. Changes are added to the code base by [merging the pull request](https://docs.github.com/en/github/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request).
9. A new problem is identified (and the whole cycle starts again).

That's the workflow, but how do you get the most out of code review, both as the reviewer and writer?
Here's some tips about getting the most out of code review:

### Tips for the writer
- Put context around the changes you are proposing, linking any relevant issues, prior pull requests, or relevant code/media.
- Review your own pull request before requesting the review of someone else; check the `Files Changed` tab.
- If a pull request is still in progress change it to a draft so no one reviews it before you are ready.
- Try to make sure your pull requests aren't too long! Code reviewing fatigue is very real.
- Highlight for the reviewer what kind of feedback you are looking for.
- Try to explain or ask for help on any peculiar parts of your PR or if there's any parts you are stuck on.
- Accept reviews with a helpful frame of mind -- it's perfectly okay to be wrong!

### Tips for the reviewer
- Check that the pull request meets the goals that the writer is intending.
- If you don't understand, ask more questions!
- Take careful review of areas that are more complex or seem odd.
- Give reviews loaded with [empathy and positivity](https://slack.engineering/on-empathy-pull-requests/) !
- Utilize suggestions where possible.
- If you are completely lost, don't be afraid to ask the writer to reconfigure or expound on what they mean.

### Recommended reading:  
- [Effective code reviews](https://medium.com/@omarmeky/effective-code-reviews-4bca0da61dcc)
- [9 Tips for Opening a Better Pull Request](https://www.mutuallyhuman.com/blog/9-tips-for-opening-a-better-pull-request/)
- [Writing proper GitHub issues](https://medium.com/nyc-planning-digital/writing-a-proper-github-issue-97427d62a20f)
- [On Empathy and Pull Requests](https://slack.engineering/on-empathy-pull-requests/)
- [Best practices for Code Review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/)
- [Writing Great Scientific Code](http://alexanderganderson.github.io/code/2016/10/12/coding_tips.html)
- [Six Commandments for Writing Good Code](https://www.toptal.com/software/six-commandments-of-good-code)
