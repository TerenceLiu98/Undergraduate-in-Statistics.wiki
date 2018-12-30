## Preparation

### Code of Conduct
Please follow <a href = "https://opensource.guide/code-of-conduct/"> Open Source Guide code-of-conduct </a>

### Environment

Please install `Jupyter-Notebook` which means you need a `python` environment. **`Python` in this article refers to `Python3.x`**

This is the list of the package you may need:
 * numpy
 * scipy
 * pandas
 * matplotlib
 * sklearn

## contribution

We always welcome contributions, whether it's simple typos fixes, BUG fixes, or new articles. Please feel free to ask questions or initiate PR. We also value documentation and integration with other open source projects, and welcome contributions in this area.

## GitHub Workflow

We will use `master` as the main branch.

**The following is a workflow commonly used by open source contributors:**

1. Fork the repository to your GitHub;
2. Clone the repository after fork to local;
3. Create a new branch and conduct development operations on the new branch;
4. Keep the branch in line with remote master branch (through ` fetch ` and ` rebase ` operation);
5. Commit changes locally (note that commit log remains concise and canonical);
6. Push the commit to fork's warehouse;
7. Create a pull request (PR) .

For further information, please check <a href="https://guides.github.com/introduction/flow/"> GtHub Flow </a>

## Code review

All code needs to be reviewed by the committer. Here are some principles we recommend:

- readability: the code follows our development specifications(bull shit), and important code requires detailed comments and documentation;
- elegance: concise code, high degree of reuse, with a perfect design;
- testing: important code needs to have complete test cases (unit tests, integration tests), and the corresponding measure is test coverage(also bull shit). In other word, you have to run the code in `Jupyter` and print the results.