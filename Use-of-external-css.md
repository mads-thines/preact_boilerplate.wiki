# Use add development specific css only
If you are in need of adding external css to your dev environment add the following file anywhere (Also means that you cannot have a dev.scss that you require in production):

```dev.scss```

Import/add whatever css you want here.

webpack.config.prod.js will exclude this file when building the project.