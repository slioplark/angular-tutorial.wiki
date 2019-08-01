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

# 加入 router 標籤
```html
<router-outlet></router-outlet>
```