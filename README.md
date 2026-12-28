# Blog API

The API behind the blog, the ham radio log and the grow log on [mabus.ai](https://mabus.ai): a small Express service that keeps posts in SQLite. The code is in [`api/`](api/README.md).

This repository used to hold a React front end too. The site has its own code now, so the front end was removed. It is still in the Git history.

```bash
cd api
npm ci
npm test
npm run dev   # port 3301
```
