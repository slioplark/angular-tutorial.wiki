# 新增 Dialog 與 OpenDialog Component
```
ng g c Dialog
ng g c OpenDialog
```
* DialogComponent：用來開啟 dialog 的 component
* OpenDialogComponent：當 dialog 需開啟時，會載入的 component

# 寫入 entryComponents
因為 OpenDialogComponent 是「動態載入」的 component，所以需寫入 entryComponents 陣列。
```ts
@NgModule({
  entryComponents: [
    OpenDialogComponent
  ]
})
```

# 新增 click 事件的 button
`dialog.component.html`
```html
<button (click)="openDialog()">Open Dialog</button>
```
* openDialog()：透過方法以觸發 dialog。

# 傳 data 並開啟 dialog
### 1. 依賴注入 MatDialog
```ts
constructor(private dialog: MatDialog) { }
```
### 2. 使用 open 方法
主要有兩個參數，一個是開啟 dialog 的 component，另一個是 dialog 的「設定」參數。  
> 設定參數是以「物件」格式傳入，可設定高度、寬度，或傳入 data 以顯示資料。  
```ts
openDialog() {
    const dialogRef = this.dialog.open(OpenDialogComponent, {
      width: '500px',
      data: { title: 'Install Angular' }
    });

    dialogRef.afterClosed().subscribe(result => {
      console.log('The dialog was closed');
    });
  }
```