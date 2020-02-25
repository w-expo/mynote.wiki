### 描述：  
* 弹框页面样式。  
* 可做子组件

***


### HTML：
```
<div class="updateImg">
  <div class="update_center">
    <p class="title">选择图片</p>
    <div class="left">..</div>
    <div class="right">..</div>
    <div class="bottom">..</div>
  </div>
</div>
```
### CSS:  
```
  .updateImg{  //半透明灰遮罩层
    background: rgba($color: #000000, $alpha: 0.5);
    width: 100%;
    height: 100%;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 3001;
    .update_center{  //白底弹框
      width:900px;
      height:600px;
      background:rgba(255,255,255,1);
      border-radius:5px;
      position: fixed;
      left: 50%;
      top: 50%;
      margin-left: -450px;
      margin-top: -300px;
      z-index: 100;
      .title{  //标题
        font-size:16px;
        color: #333333;
        border-bottom: 1px solid #f5f5f5;
        padding-top: 16px;
        padding-bottom: 16px;
        padding-left: 33px;
        margin: 0;
      }
      .left{  //左部
        width: 129px;
        height: 500px;
        float: left;
        border-right: 1px solid #f5f5f5;
      }
      .right{  //右部
        width: 730px;
        height: 430px;
        float: left;
        position: relative;
      }
      .bottom{  //底部
        width: 900px;
        height: 50px;
        border-top: 1px solid #f5f5f5;
        float: left;
      }
   }
}
```
