# Use add development specific css only
If you are in need of adding external css to your dev environment update the following file with imports and/or css.

```src/assets/styles/vendor/dev.scss```

webpack.config.prod.js will exclude this file when building the project. Currently excluded by filename which means that you cannot have a dev.scss that you require in production.