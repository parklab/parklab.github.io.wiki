# Park Lab Website Wiki

This Wiki contains Documentation on updating the Park Lab website, as well as information about its infrastructure.

The lab website is written using the static site generator [Jekyll](https://jekyllrb.com/). A GitHub Actions Workflow performs the task of processing files from the `staging` and `main` branches and placing the generated code into the `gh-pages` branch, and deploying it to a GitHub Pages site. More details are provided in the [Deployment and Version Control](https://github.com/parklab/website/wiki/Deployment-and-Version-Control) section.