## Dump all routes
```js
constructor(private router: Router) {}

ngOnInit() {
  console.log('=====> 🔥CONFIGURED ROUTES: ', this.router.config);
}
```