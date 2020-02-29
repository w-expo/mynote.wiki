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
* 要注意：this的不同，所以在data中toolbar的this.quill，在methods中写法应为this.$refs.myQuillEditor.quill

### 自定义视频：
* 参考https://blog.csdn.net/qq_43526066/article/details/99723890
* 要注意：import * as Quill from 'quill'要改为const Quill = require('quill');
* 其中可再setAttribute一些属性，如下：
```
  static create (value) {
    const node = super.create(value)
    // 添加video标签所需的属性
    node.setAttribute('controls', 'controls')   // 控制播放器
    node.setAttribute('type', 'video/mp4')
    node.setAttribute('style', 'object-fit:fill;width: 100%;')
    node.setAttribute('preload', 'auto')    // auto - 当页面加载后载入整个视频  meta - 当页面加载后只载入元数据  none - 当页面加载后不载入视频
    node.setAttribute('webkit-playsinline', 'true') // 兼容ios 不全屏播放
    node.setAttribute('playsinline', 'true')
    node.setAttribute('x-webkit-airplay', 'allow')
    // node.setAttribute('x5-video-player-type', 'h5') // 启用H5播放器,是wechat安卓版特性
    node.setAttribute('x5-video-orientation', 'portraint') // 竖屏播放 声明了h5才能使用  播放器支付的方向，landscape横屏，portraint竖屏，默认值为竖屏
    node.setAttribute('x5-playsinline', 'true') // 兼容安卓 不全屏播放
    node.setAttribute('x5-video-player-fullscreen', 'true')    // 全屏设置，设置为 true 是防止横屏
    node.setAttribute('src', this.sanitize(value))
    return node
  }
```
