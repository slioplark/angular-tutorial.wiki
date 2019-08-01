# 新增 routing module
`ng g m layout --routing`

# 設定 routes 的 path 與 component
當 path 為 `content` 時，angular 將載入 `ContentComponent`。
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
為了提供其它 module 使用 routing，需將 RouterModule 放至 export 陣列。
```ts
@NgModule({
  exports: [RouterModule]
})
```