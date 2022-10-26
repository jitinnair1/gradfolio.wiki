### Using your GitHub username profile

If you want to site to be available at `https://<username>.github.io`:

1. While forking (i.e. after you have clicked "Use this template"), name the repository as "username.github.io"
2. Change the `_config.yml` like this:

```yaml
baseurl: "/"
url: "https://username.github.io"
```

Now, after under Settings -> Pages choose `gh-pages` as the branch from which the site is deployed

### Using a custom domain

If you want to site to be available at `https://customdomain.com`:

Change the `_config.yml` as:

```yaml
baseurl: ""
url: "https://customdomain.com"
```

Then you can add a custom domain under Settings -> Pages -> Custom Domain. Also, [you will need to add `A` records or `CNAME` record with your DNS provider](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain).