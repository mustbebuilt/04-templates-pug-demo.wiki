Additional routes for route/routes.js

```javascript
router.get("/example", (req, res) => {
  return res.render("example", {
    title: "PUG Example",
    message: "Hello PUG Template",
  });
});
```