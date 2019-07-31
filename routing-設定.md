# 新增 routing module
`ng g m layout --routing`

# 設定 routes 的 path 與 component
```ts
const routes: Routes = [
  { path: 'content', component: ContentComponent }
];
```

# import routes
```ts
@NgModule({
  imports: [RouterModule.forChild(routes)]
})
```

# export RouterModule
```ts
@NgModule({
  exports: [RouterModule]
})
```
