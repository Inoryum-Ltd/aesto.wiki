After installing & activating the theme the next step is to configure the search. In order to make the search functionality work we need to create **Content API Key** from ghost admin & then need to put the API key in Ghost head. To create **Content API Key** follow the steps

From Ghost admin, click **Integrations** from the sidebar menu, then click **+ add custom integration**.

![figure1](https://res.cloudinary.com/dgm5fyoub/image/upload/v1586166709/ghost-documantation/dtn9snaa9ewdrzpelcde.png)

Now, give the new integration a name, for example, **Search** and click **Create**.

![figure2](https://res.cloudinary.com/dgm5fyoub/image/upload/v1586166709/ghost-documantation/jjxm702nwfir0daa7mdf.png)

Now the new **Content API Key** is Created. after created the page will look like below

![figure3](https://res.cloudinary.com/dgm5fyoub/image/upload/v1586166873/ghost-documantation/xirxd0hxhulnvbfj0bfi.png)

Next, click **Code injection** from the sidebar menu and add the following code to the **Blog Header** box and replace the `XXXX` value with your **Content API KEY**.

```
<script>
  var content_key = 'XXXX';
</script>
```

Click **Save** & your search functionality will be working Just Fine.



