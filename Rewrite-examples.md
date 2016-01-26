### Rewrite for WordPress

```
rewrite {
  if    {path} not_match ^\/wp-admin
  to    {path} {path}/ /index.php?_url={path}&{query}
}
```