### 描述：
* quill插件的引用
* quill上传图片的改写——自定义其触发的事件
* 此改写是为了实现选择自己服务器上的图片，而不是上传图片生成base64

### 1. HTML
```
<div @click="qlImgUpdate()" id="qlImgUpdate" ref="qlImgUpdate"></div>
<quill-editor
   v-model="content"  //未用到
   ref="myQuillEditor"
   style="height: 500px;"
   :options="quillOption">
</quill-editor>
```
### 2. JS
#### 2.1. 引入
```
import { quillEditor } from "vue-quill-editor";
import "quill/dist/quill.core.css";
import "quill/dist/quill.snow.css";
import "quill/dist/quill.bubble.css";

export default {
  components: {
    quillEditor
  },
  data() {   
    return {
      quillOption: {
        placeholder: '',
        theme: 'snow', 
        modules: {
            toolbar: {
                // container为工具栏，可自行配置
                container: [
                  [{'size': ['small', false, 'large', 'huge']}],
                  [{'align': []}],
                  ['link', 'image', 'video']
                ],  
                // 事件重写
                handlers: {
                  image: function image() {
                    // 点击上传图片按钮，将触发操作改为id=lImgUpdate的事件
                    document.querySelector('#qlImgUpdate').click()
                  }
                }  
            }
         }
      },
   }
}
```
#### 2.2. 选择图片后，将图片插入光标位置
```
    updateSubmit: function(fourData) {
        this.isUpdate = false;
        let url = this.$store.state.app.url + fourData[0].url
        // 以下是重点
        let length = this.$refs.myQuillEditor.quill.getSelection(true).index; //获取光标位置
        this.$refs.myQuillEditor.quill.insertEmbed(length, 'image', url); //插入图片
        this.$refs.myQuillEditor.quill.setSelection(length + 1) //光标位置后移
    },
```

### 其他：
* quill自定义图片直接上传到服务器的方法参考：https://www.cnblogs.com/wzfwaf/p/11195678.html
* 要注意：this的不同，所以在data中toolbar的**this.quill**，在methods中写法应为**this.$refs.myQuillEditor.quill**

### 自定义视频：
* 参考https://blog.csdn.net/qq_43526066/article/details/99723890
* 要注意：import * as Quill from 'quill'要改为**const Quill = require('quill');**

***
