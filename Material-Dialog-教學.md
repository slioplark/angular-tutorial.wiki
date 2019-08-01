# 新增 Dialog 與 OpenDialog Component
```
ng g c Dialog
ng g c OpenDialog
```
* DialogComponent：用來開啟 dialog 的 component
* OpenDialogComponent：當 dialog 被開啟時，會載入的 component

# 寫入 entryComponents
因為 OpenDialogComponent 是「動態載入」的 component，所以需寫入 entryComponents 陣列。
```ts
@NgModule({
  entryComponents: [
    OpenDialogComponent
  ]
})
```

# 新增 event binding 以觸發 dialog 的 button
`dialog.component.html`
```html
<button (click)="openDialog()">Open Dialog</button>
```

# 依賴注入 MatDialog
`dialog.component.ts`
```ts
constructor(private dialog: MatDialog) { }
```

# 觸發 dialog
透過 open 方法可「指定」開啟的 dialog component，也能設定 width 與傳入 component 的 data。
`dialog.component.ts`
```ts
openDialog() {
    const dialogRef = this.dialog.open(OpenDialogComponent, {
      width: '500px',
      data: {}
    });

    dialogRef.afterClosed().subscribe(result => {
      console.log('The dialog was closed');
    });
  }
```