## Vue3入门到实战（URL）

### 001：VUE文件结构

main.ts

```ts
// 引入createApp用于创建应用
import { createApp } from  'vue'
//引入App根组件
import  App  from  './App.vue'
//调用App
const  app=createApp(App)
app.mount('#app')
```

App.vue（vue基本标签）

```html
<template> 
	<!--html结构--> 
</template>

<script lang="ts">
	 //JS或TS 
</script> 

<style scoped>
	 /*样式*/ 
</style>
```

### 002：设置代码片段

![](Vue3%E8%87%AA%E7%AC%94%E8%AE%B0_md_files/image_20250410102056.png?v=1&type=image&token=V1:VLnMrF_DK764cEuVPRukz38oMB3hjvDkXBOcSLbiAqk) 然后创建一个代码片段名。 代码：

```ts
{
  "vue3模板": { //快捷输入的时候显示的提示
    "prefix": "v3",//输入的前缀，就是输入这个会有提示
    "description": "vue3模板",//描述
    "body": [//字符串数组，会输出的内容，如果内容含有 双引号，需要转义，比如最下面的lang=\"ts\"
    "<template>",
    " <div></div>",
    "</template>",
    "",
    "<script lang=\"ts\" setup>",
    "",
    "</script>",
    "",
    "<style scoped>",
    "</style>",
    ""
    ]
  },
}
```

![](Vue3%E8%87%AA%E7%AC%94%E8%AE%B0_md_files/image_20250410102814.png?v=1&type=image&token=V1:GlPw6cIq6P7WgWGt9dJdoEAXggwR4UhaofZC0LOH3EU)

### 003：响应式对象 ref、 reactive

**reactive**重新分配一个新对象，**会失去**响应式 (**[Object.assign](https://blog.csdn.net/weixin_47619284/article/details/125900605)**)

```ts
//解决办法： 可以使用Object.assign去整体替换
let car = reactive({brand:'宝马',price:100})
Object.assign(car,{brand:'奥迪',price:30})//把assign第一个参数后的对象属性覆盖第一个对象的属性
```

**ref**重新分配一个新对象，**不会失去**响应式

```ts
car.value = {brand:'奥迪',price:30}
//解释：只要ref动了value，就是响应式对象。
```

### 004：toRefs 与 toRef（URL）

toRefs()：把一个reactive定义对象变成一个ref所组成的对象

recative解构赋值，会失去响应式：

```ts
 let person = reactive({name:'张三',age:18})
 let {name,age} = person //name和age不再是响应式
```

解决办法:

```ts
 let person = reactive({name:'张三',age:18})
 let {name,age} = toRefs(person)
```

toRef()：把一个reactive定义对象可以单独赋值，让变量成为响应式

```ts
 let person = reactive({name:'张三',age:18})
 let refName = toRef(person,'name')
```

### 005：computed计算属性（URL）

计算属性依赖的数据，只要数据发生改变，才会重新计算

```ts
let fullName = computed(()=>{
  return firstName.value + lastName.value //fullName依赖了firstName和lastName两个ref数据
})
```

但上面的写法，只能读不能重新赋值给fullName要让fullName 能读能改：↓

```ts
function changeFullName(){
  fullName.value = 'li-si'
}

//=============计算属性===============
let fullName = computed({
  get(){
	return firstName.value + lastName.value
  },
  set(val){ //val = fullName.value = 'li-si'
	const[s1,s2] = val.split('-')
	firstName.value = s1
	lastName.value = s2
  }
})
```

#### 题外话01：解释v-model 和 v-bind:value

```html
<input type ="text" v-bind:value="firstName"> v-bind:value（单向绑定数据标签）。简写形式【:value】
<input type ="text" v-model="firstName"> v-model（双向绑定数据标签）
```

### 006：watch 监视_情况① ref定义的数据（URL）

watch：监视ref定义的基本类型数据 注：计算属性返回一个新的**计算值**，而watch可以监听数组或者深度对象变化从而做出响应

```ts
const refValue = ref('80')
const stopWatch = watch(refValue,(newValue,oldValue)=>{ //监视ref响应式基本类型
  console.log(newValue) //新值
  console.log(oldValue) //旧值
  stopWatch() //解除监视
},{deep:true,immediate:true}) 
/*
  watch第一个参数是：被监视的数据
  watch第二个参数是：监视的回调
  watch第三个参数是：配置对象（depp、immediate等...）
  deep开启深度监视(reactive默认开启深度监视)
  immediate立即监视
*/
```

**当要监视响应式对象中的某个属性，而非整个对象时：要写成函数式**

```ts
person = reactive({age:18,car{c1:'大车1',c2:'大车2'}})
watch(()=>return person.age,(newValue)=>{
  console.log('reactive.name变化了')
})
```

**当监视对象里的属性，那么最好写函数式** 注意点:若是对象监视的是地址值，需要关注对象内部，需要手动开启深度监视。

```ts
person = reactive({age:18,car{c1:'大车1',c2:'大车2'}})
watch(()=>person.car,(newValue)=>{
  console.log('reactive.name变化了')
},{deep:true})
//开深度监视可以把car属性一起监视，否则只监视对象地址值
```

**当监视上述的多个数据时，使用数组试**

```ts
person = reactive({age:18,car{c1:'大车1',c2:'大车2'}})
watch([()=>person.car,()=>person.car.c1],(newValue)=>{
  console.log('reactive.name变化了')
},{deep:true})
```

### 007：watchEffect 不用指明监视的数据（函数中用到的那些属性，那就监视那些属性）（URL）

```ts
 const refValue = ref('80')
 watchEffect(()=>{
   if(refValue >=100){
     console.log('refValue 被触发')
    }
 })
```

### 008：标签的ref属性（URL）

作用：用于注册模板引用，可以动态获取ref绑定的元素对象。

* 用在普通DOM 标签上，获取的是DOM 节点。

* 用在组件标签上，获取的是组件实例对象。

```ts
<h1 ref="title">北京</h2>
import {ref} from 'vue'
//创建一个title，用于存储ref标记的内容
let title = ref() //返回的是‘北京’
```

#### 题外话02：scoped（局部样式）只影响当前模板的样式。无脑加

```html
<style scoped> </style>
```

#### 题外话03：定义暴露defineExpose

```ts
子:person.vue
let title = ref(0)
let a = ref(1)
let b = ref(2)
let c = ref(3)
defineExpose({a,b,c}) //person只暴露a b c
======================================================
父:App.vue
<template>
<person ref="ren">
</template>
let ren = ref()
console.log(ren.value)//person(子)的实例对象
```

### 009：props（URL）

作用：用于接收标签参数

```ts
父:App.vue
<person ab="哈哈">
========================================================
子:person.vue
<h2>{{ab}}</h2> 这里能直接用ab
//接收传入值，同事将props保存起来
let value = defineProps(['ab'])
console.log(value.ab)
```

### 010：生命周期钩子（URL）

**创    建：**`setup()` **挂载前：**`onBeforeMount(()=>{ console.log('挂载前')})` **挂载完：**`onMounted( ()=>{ console.log('挂载完毕')} )` **更新前：**`onBeforeUpdate( ()=>{ console.log('更新前')} )` **更新完：**`onUpdate( ()=>{ console.log('更新完毕')} )` **卸载前：**`onBeforeUnmount( ()=>{ console.log('卸载前')} )` **卸     载：**`onUnmounted( ()=>{ console.log('卸载完毕')} )`

### 011：Hooks（URL）什么是hook ？—— 本质是一个函数，把setup 函数中使用的Composition API 进行了封装。自定义hook 的优势：复用代码, 让setup 中的逻辑更清楚易懂。

![](Vue3%E8%87%AA%E7%AC%94%E8%AE%B0_md_files/image_20250418162528.png?v=1&type=image&token=V1:depWOkfDRJke_WO_zTRqcyiDjJufU0HEbAIp4k0_cB4)

```ts
userDog.ts:
 export default function(){
    //数据
    let a = reg('18')
    //方法
    function fun01(){}
    return {a,fun01} //抛出方法和数据
}

person.vue:
 <button @click="fun01">运行hook里面的方法</button>
 <script lang="ts" setup name="Person">
    import useDog from '@/hooks/useDog'
    const {a,fun01} = useDog() //解构赋值
 </script>
}
```

#### 题外话04：axios：它提供了一种简单、高效的方式发送异步 HTTP 请求（如 GET、POST 等），并支持请求/响应拦截、自动转换 JSON 数据、取消请求等高级功能。

```ts
import axios from 'axios' //默认暴露
 async function getJson(){
  let result =await axiso.get('https://*****.***.index.php')
  console.log(result.data)
  }
  
 async function getJson(){
  let result =await axios.post('https://*****.***.index.php', {
	key1: 'value1',  // 请求体数据（对象会被自动转为JSON）
	key2: 'value2'
  })
  console.log(result.data)
  }
```

### 012：路由（URL）

路由管理器，用于构建单页面应用（SPA, Single Page Application）。它允许你在 Vue 应用中定义路由，并根据用户的导航操作动态地加载不同的组件，而无需重新加载整个页面。 route：路由（1path对应1component组件，2path对应2component组件） router：路由器是管理一个一个路由（route） ![](https://i-blog.csdnimg.cn/direct/a0c2d1623fba4663839b8297cb7d3a91.png) **①用于展示区展示用：** 在src文件夹下新建views文件夹，并在views里新建3个页面文件。（绿色部分为展示区） ![](https://i-blog.csdnimg.cn/direct/a85de868fc10434080d0ffc9a70349a5.png)

```ts
 aboutPage.vue:
<template>
  <div class="about">
    <h2>大家好，这里是展示区</h2>
  </div>
</template>

homePage.vue:
<template>
  <div class="home">
    <h2>大家好，这里是首页</h2>
  </div>
</template>

newsPage.vue:
<template>
  <div class="news">
    <h2>大家好，这里是新闻页</h2>
  </div>
</template>
```

**②创建一个路由器，并暴露出去：** 在src文件夹下新建router文件夹，并在router里新建index.ts的文件。 ![](https://i-blog.csdnimg.cn/direct/e9354274130e4c68be51a31820f298ec.png)

```ts
index.ts://创建路由器，并暴露出去
// 第一步：引入createRouter
import { createRouter, createWebHistory, createWebHashHistory} from 'vue-router'
//引入组件
import Home from '@/components/homePage.vue'
import About from '@/components/aboutPage.vue'
import News from '@/components/newsPage.vue'
import NewsDetail from '@/components/NewsDetailPage.vue'
 
//第二部：创建路由器
const router = createRouter({
  history: createWebHistory(),//路由器的工作模式，History模式URL更加美观，不带有#
  //createWebHashHistory(),Hash模式兼容性更好，因为不需要服务器端处理路径
  routes: [
    {
      name:'homePage'
      path:'/01',//路径要有斜杠
      component: Home //什么路径对应什么组件
    },
    {
      name:'aboutPage'
      path:'/02',
      component: About
    },
    {
      name:'newsPage'
      path:'/03',
      component: News
      //嵌套路由（子集）
      children:[{
        name:"newsDetailPage"
        path:'04', //子集不用加斜杠
        component:NewsDetail
      }]
    },
    {
      path:'/',
      redirect:'//01' //路由重定向
    }
  ], // 配置路由规则的数组
})
export default router // 暴露出去router
```

**③在main.ts引入上面创建的路由器**

```ts
main.ts:
// 引入createApp用于创建应用
import { createApp } from 'vue'
//引入App根组件
import App from './App.vue'
//引入路由器
import router from './router/index.ts'
//创建应用
const app=createApp(App)
//使用路由器
app.use(router)
//挂载整个应用到app容器中
app.mount('#app')
```

**④在App.vue父组件进行布局**

```ts
<script setup lang="ts">
// 引入路由组件
import { RouterView,RouterLink } from 'vue-router';
</script>
 
<template>
<div>
  <!--标题-->
  Vue路由测试
</div>
 
<div>
  <!--按钮-->
  <RouterLink to="/01" active-class="active">
    首页
  </RouterLink>
 
  <RouterLink to="/03" active-class="active">
    新闻
  </RouterLink>
 
  <RouterLink to="/02" active-class="active">
    关于
  </RouterLink>
</div>
 
<div>
  <!--展示区 占位-->
<RouterView></RouterView>
</div>
</template>
 
<style scoped>
<!--样式自行添加，简单点可以把代码给AI，让它给你出样式-->
</style>
```

### 012：路由-to的两种写法（URL）

**①** to="/01" 【字符串跳转】 **②** :to="{ path:'/01' }" 或 :to="{ name:'homePage' }" 【路径跳转和名字跳转】

### 013：路由传参（query）（URL）

**传递参数：**

```ts
<!--第一种写法-->
<RouterLink to="/01?key=value&key2=value2"></RouterLink>
<!--第二种写法-->
<RouterLink :to="{
    path:'/01',
    query:{
	  key:value,
	  key2:value2
    }
  }"
>
</RouterLink>
```

**接收参数：**

```ts
<template>{{ route.query.key2 }}</template>
<script setup lang="ts">
import {useRoute} from 'vue-router'
const route = useRoute()
</script>
```

### 014：路由传参（params）（URL）

params传参时，需要提前在路由规则中（router\index.ts）占位

```ts
  {
    name:'homePage'
    path:'/01/:key/:key2/:key3?', //占位，?可选参数
    component: Home 
  },
```

**传递参数：**

```ts
<!--第一种写法-->
<RouterLink to="/01/value/value2"></RouterLink>

<!--第二种写法-->
<RouterLink :to="{
    name:'homePage', //params的对象写法，必须使用name配置项，不能用path
    params:{
	  key:value,
	  key2:value2
    }
  }"
>
</RouterLink>
```

**接受参数：**

```ts
<template>{{ route.params.key2 }}</template>
<script setup lang="ts">
import {useRoute} from 'vue-router'
const route = useRoute()
</script>
```

### 015：replace属性（URL）

1. 作用：控制路由跳转时操作浏览器历史记录的模式。【不能后退】

2. 浏览器的历史记录有两种写入方式：分别为 push 和 replace ：

* push 是追加历史记录（默认值）。

* replace 是替换当前记录。

3. 开启 replace 模式：

```ts
<RouterLink replace to="/01/value/value2"></RouterLink>
```

### 016：编程式路由连接（URL）

```ts
 import {useRoutre} from 'vue-router'
 const router = useRouter() //把整个路由器握在手中
 //可以用push（保留记录）或者replace（替换记录），两种跳转模式
 //①字符串写法
 router.push('/01') ;
 router.push({ path: '/01', replace: true })
 //②对象写法，to怎么写，push也怎么写。
 router.push({name:'homePage', 
 query:{
	key:value,
	key2:value2
    },
 }) 
```

### 017：pinia_集中式状态（数据）管理（URL）

![pinia](Vue3%E8%87%AA%E7%AC%94%E8%AE%B0_md_files/pinia.png) 需要把共享的数据交给集中式状态管理，而不是组件自身的数据

* vue2：使用vuex

* vue3：使用pinia

**安装pinia：** npm i pinia **引入pinia：**

```ts
//main.ts
import { createApp } from 'vue'
import App from './App.vue'
const app = createApp(App)
//第一步 引入pinia
import { createPinia } from 'pinia'
//第二部 创建pinia实例
const pinia = createPinia()
//第三部 安装pinia
app.use(pinia)
app.mount('#app')
```

引入以后查看是否引入成功: ![alt text](Vue3%E8%87%AA%E7%AC%94%E8%AE%B0_md_files/createpinia.png)

### 018：pinia_存储+读取数据（URL）

新建一个pinia文件：scr>store>const.ts **选项式写法:**

```ts
import {defineStore} from 'pinia'

export const useConstStore = defineStore('const',{ //第一个参数为唯一标识，跟文件名一致
    //actions里面是一个一个的方法，可以写业务逻辑
    actions:{
      add(value){
        this.count += value
      }
    },
    //state() 为真正存储数据的地方(属性)
    state:()=>{
        return{
            count:100,
            name:'zhangsan',
            val:JSON.parse(localStorage.getItem('talkList') as string) || [],
        }
    },
    //getters 类似于computed计算属性，用来封装计算属性，有缓存的功能
    getters:{ 
        computedCount(state){
            return state.count * 2
        }
    }
})

```

**组合式写法:**

```ts
import {defineStore} from 'pinia'

export const useConstStore = defineStore('const',()=> {
  const count=100
  const name='zhangsan'
  const val=JSON.parse(localStorage.getItem('talkList') as string) || []
  function add(value){
    this.count += value
  }
  // 在组合式中,没有getters,只有用计算属性替代
  const computedCount = computed(() => {
    return count.value * 2
  })
  return{ count,name,val,add }
})

```

注:选项写法和组合式写法二选一,建议组合式写法

const.vue(读取和修改数据)

```ts
<script setup lang="ts">
//引入store
import {useConstStore} from '@/store/const.ts'
//使用useConstStore，得到一个专门保存数据的store对象
const constStore = useConstStore()
//读取数据:
coonsole.log(constStore.count)
//或
coonsole.log(constStore.$state.count)

//修改数据（第一种）
constStore.count += 10
//修改数据（第二种）
constStore.$patch({
 count:30,
 name:'lisi',
})
//修改数据（第三种）,使用actions方法修改数据
constStore.add(10)

//解构赋值:在pinia中解构赋值的时候,使用stortToRefs方法,它只关注sotrt中的数据
//而不会对方法等进行ref包裹(使用vue的toRefs方法会把所有信息都包裹进去)
import {stortToRefs} from 'pinia'
const {conut,name} = stortToRefs(constStore)

//通过 store 的 $subscribe() 方法侦听 state(属性) 及其变化 (如 watch)
constStore.$subscribe((mutate,state)=>{
 //刷新不丢失
 localStorage.setItem('talk',JSON.stringify(talkList.value))
})
</script>
```

### 019：组件通讯一_props（URL）父↔子

**理解：父组件通过 props 将数据和方法传递给子组件，子组件通过 defineProps 接收这些数据和方法，并在按钮点击时调用父组件传递的方法 (sendToy)，实现从子组件向父组件传递数据的功能。**

```ts
父:father.vue
<child :car="car" :sendToy="getToy" /> 
let car = ref('奔驰') //传子组件的数据

function getToy(value){//接收到子组件传递过来的数据
  console.log(value) 
} 
子:child.vue
<h1>{{car}}</h1>
<button @click="sendToy('玩具')">送玩具</button>
defineProps(['car','sendToy']) //接收父组件的数据
```

### 020：组件通讯二_自定义事件（URL）子→父

**理解：子组件通过 defineEmits 定义并触发自定义事件，将数据发送给父组件；父组件通过监听该自定义事件接收子组件传递的数据。**

```ts
父:father.vue
//给子组件绑定事件,事件建议用肉串命名法,方便区分
<child @send-event="saveToy" /> 
function saveToy(value){
  console.log(value) //value返回子数据666
  }
子:child.vue
<button @click="emits('send-event',666)">送玩具</button>
//声明事件
const emits = defineEmits(['send-event'])
```

### 021：组件通讯三_mitt（URL）任意组件通信

先安装mitt: npm i mitt src >utils > mitt.ts

```ts
//引入mitt
import mitt from 'mitt'
//调用mitt得到emitter,emitter能:绑定事件、触发事件、解绑事件
const emitter = mitt()
//暴露emitter
export default emitter
// emitter.on('event1',(value)=>{console.log('event1被调用')}) 绑定事件，第一个参数为事件名，第二个参数为事件回调函数
// emitter.emit('event1','value') 触发event1事件
// emitter.off('event1')  解绑event1事件
// emitter.all.clear() 清空所有事件
```

vue组件就能使用

```ts
//引入mitt
import emitter from '@/utils/mitt'
//绑定事件
emitter.on('event1',(value)=>{console.log('event1被调用')})
//其他vue组件就能触发事件
emitter.emit('event1','value')
```

### 022：组件通讯四_v-model（URL）父↔子

**理解：子组件通过 defineProps 接收父组件传递的绑定值，通过 defineEmits 触发更新事件，实现 v-model 的双向绑定机制。** 实际应用中很少直接用v-model自己写组件，UI组件库大量使用v-model

```ts
<!---v-model双向绑定-->
<input type="text" v-model="username">
<!---v-model的底层原理-->
<input type="text" :value="username" @input="username = $event.target.value"> 
```

v-model用在组件标签上

```ts
//自己封装一个双向绑定的组件<MyComponent/>如:<el-input v-model="username" />
<MyComponent :modelValue="username" @update:modelValue="username = $event" />
//上面等同于下面
<MyComponent v-model="username" />
```

MyComponent.vue(子)

```ts
<input type="text" :value="modelValue" @input="emit('updateModelValue($event.target.value)')">
<script setup lang="ts" name='MyComponent'>
 defineprops(['modelValue'])
 const emit = defineEmits(['update:modelValue'])
</script>
```

### 023：组件通讯五_$attrs（URL）爷→孙(要借助父组件传值)

**理解：爷组件传值,父组件不通过props接收数据,而是通过$attrs把值传给孙组件** 爷:father.vue

```ts
<child :a='a' :b='b' v-bind="{c:100,d:200}" :getvalue='getvalue'>
function getvalue(value){
 console.log(value) //value返回子数据666
 }
```

父亲:child.vue

```ts
<--!不用defineprops接收数据,数据会保留在$attrs里-->
<GrandChild v-bind='$attrs'>
```

子:GrandChild.vue

```ts
<button click="getvalue('values')">点我给祖传数据</button>
defineprops(['a','b','c','d','getvalue'])
```

### 024：组件通讯六_refs与parent（URL

* $refs用于:父→多个子组件数据 **理解：父组件通过$refs获取所有子组件的实例对象**

```ts
子:child.vue
let title = ref(0)
let a = ref(1)
let b = ref(2)
let c = ref(3)
defineExpose({title}) //只向外部暴露title
======================================================
父:father.vue
<template>
  <button @click="getAllChild($refs)">点我获取所有子组件实例对象</button>
  <child ref="child1"/>
  <child ref="child2"/>
</template>
import child from '@/components/child.vue'
function getAllChild(refs:Refs){
  console.log(refs) //refs返回所有子组件实例对象
  for(let key in refs){
    console.log(refs[key].title) //refs[key]返回子组件实例对象，refs[key].title返回子组件实例对象的title
  }
}
```

* $parent用于:子→父 **理解：子组件通过$parent获取父组件的实例对象**

```ts
子:child.vue
<button @click="getParent($parent)">点我获取父组件实例对象</button>
function getParent(parent:any){
  console.log(parent) //parent返回父组件实例对象
}
======================================================
父:father.vue
<template>
  <child ref="child1"/>
</template>
import child from '@/components/child.vue'

let title = ref('title')
defineExpose({title})
```

### 024：组件通讯七_provide_inject（URL）爷→子→孙

**理解：爷组件通过 provide 提供响应式数据和方法，子或孙组件通过 inject 接收并使用这些数据，实现深层嵌套组件间的数据传递。** 爷:father.vue

```ts
import {ref,provide} from 'vue'
let title = ref('title')

function editTitle(value){
  title.value = value
}
//向子孙组件提供数据
provide('title',title)
provide('editTitle',editTitle)
```

子/孙:child.vue

```ts
import {inject} from 'vue'
let title = inject('title','默认值')
let editTitle = inject('editTitle',()=>{})
function changeTitle(){
  editTitle('修改后的title')
}
```

### 025：默认插槽（URL）

src >pages > slot > category.vue(子组件) 解释:把子标签里面的标签数据放入插槽中 ![输入图片描述](Vue3%E8%87%AA%E7%AC%94%E8%AE%B0_md_files/%E5%BE%AE%E4%BF%A1%E6%88%AA%E5%9B%BE_20250429144707_20250429144856.png?v=1&type=image&token=V1:gE92GPTBw_JcywiFHdAz9Ob0cocIad3LgJ7tLqJPQcQ)

### 026：具名插槽（URL）

具有名字的插槽

```ts
父组件中：
<Category title="今日热门游戏">
  <template v-slot:s1>
    <ul>
    <li v-for="g in games" :key="g.id">{{ g.name }}</li>
    </ul>
  </template>

  <template #s2>
    <a href="">更多</a>
  </template>
</Category>
子组件中：
<template>
  <div class="item">
    <h3>{{ title }}</h3>
    <slot name="s1"></slot>
    <slot name="s2"></slot>
  </div>
</template>
```

### 027：作用域插槽（URL）

**理解：数据在子组件那边,但根据数据生成的解构,却由父组件决定**

```ts
父组件：
<Game v-slot="params"> //params =→ :games="games" a="哈哈"
  <!-- <Game v-slot:default="params"> -->
  <!-- <Game #default="params"> -->
  <ul>
  <li v-for="g in params.games" :key="g.id">{{ g.name }}</li>
  </ul>
</Game>

子组件：Game.vue
<template>
  <div class="category">
  <h2>今日游戏榜单</h2>
  <slot :games="games" a="哈哈"></slot>
  </div>
</template>

<script setup lang="ts" name="Category">
  import {reactive} from 'vue'
  let games = reactive([
  {id:'asgdytsa01',name:'英雄联盟'},
  {id:'asgdytsa02',name:'王者荣耀'},
  {id:'asgdytsa03',name:'红色警戒'},
  {id:'asgdytsa04',name:'斗罗大陆'}
  ])
</script>
```

# === 其他API ===

## 028：shallowRef 与 shallowReactive（URL）

**官方总结:** 通过使用 shallowRef() 和 shallowReactive() 来绕开深度响应。浅层式 API 创建的状态只在其顶层是响应式的，对所有深层的对象不会做任何处理，避免了对每一个内部属性做响应式所带来的性能成本，这使得属性的访问变得更快，可提升性能。

* shallowRef：只能处理value数据,再往下碰数据,就不会触发响应式更新

```ts
let myVar = ref(initialValue); ref改为 shallowRef↓
let myVar = shallowRef(initialValue);
initialValue.value = {name:'张三',age:18}; //会触发浅层响应式更新
initialValue.value.name = '张三'; //不会触发响应式更新,value再往下碰,就不可用
```

* shallowReactive：跟shallowRef同理,只处理对象最外层属性的响应式（对所有深层的对象不会做任何处理）

```ts
let car = reactive({....}); reactive改为 shallowReactive↓
let car = shallowReactive({
  name:'奔驰' //会触发浅层响应式更新
  options:{} 
    colour:'红色',//colour和price属于第二层,不会触发响应式更新
    price:100
  })
```

## 029：readonly 与 shallowReadonly（URL）

**官方总结:** 通过使用 readonly() 和 shallowReadonly() 来创建一个只读的响应式状态。只读状态的值是响应式的，但无法修改。

* readonly：用于创建一个对象的深只读副本.

```ts
let sum1 = ref(0); //sum1可以随便改
let sum2 = readonly(sum1); //sum2只读,不能改(readonly只接受ref类型数据)
```

* shallowReadonly：只作用于对象的顶层属性，内部属性还是响应式的

```ts
let car = reactive({
  name:'奔驰',
  options:{
    colour:'红色',
    price:100
  }
})
let car2 = shallowReadonly(car); //car2只读,不能改(shallowReadonly只接受reactive类型数据)
car2.name = '宝马'; //不会触发响应式更新
car2.options.colour = '蓝色'; //会触发响应式更新
```

**应用场景：**

* 创建不可变的状态快照。

* 保护全局状态或配置不被修改。

## 030：toRaw 与 markRow（URL）

* toRaw：把响应式对象返回一个非响应式的原始对象，toRaw 返回的对象不再是响应式的,不会触发响应式更新

```ts
let car = reactive({
  name:'奔驰',
  options:{
    colour:'红色',
    price:100
  }
})
let car2 = toRaw(car); //car2是普通对象,不是响应式对象
```

* markRaw：标记一个对象，使其**永远不会**变成响应式的。

```ts
let car = markRaw({...})
let car2 = reactive(car) //car2将不起作用,car2永远成为普通对象,不是响应式对象
```

## 031：customRef(自定义ref)（URL）

**作用：** 创建一个自定义的 ref ，并对其依赖项跟踪和更新触发进行逻辑控制。

实现防抖效果（ useMsgRef.ts ）封装在hooks里面：

```ts
import {customRef } from "vue";
export default function(initValue:string,delay:number){
  //track（跟踪），trigger（触发）
  let msg = customRef((track,trigger)=>{
    let timer:number
    return {
      //get何时调用？——msg被读取时候
      get(){
        track() // 告诉Vue数据msg很重要，要对msg持续关注，一旦变化就更新
        return initValue
      },
      //set何时调用？——msg被修改时候
      set(value){
      clearTimeout(timer)//清除定时器
      timer = setTimeout(() => {
        initValue = value
        trigger() //通知Vue数据msg变化了
      }, delay);
      }
    }
  }) 
  return {msg}
}
```

组件中使用：

```ts
<template>
  <div class="app">
    <h2>{{ msg }}</h2>
    <input
    type="text"
    v-model="msg"
    >
  </div>
</template>
<script setup lang="ts" name="App">
  import { ref } from 'vue'
  import useMsgRef from './useMsgRef'
  // 使用Vue提供的默认ref定义响应式数据，数据一变，页面就更新
  // let msg = ref('你好')
  // 使用useMsgRef来定义一个响应式数据且有延迟效果
  let { msg } = useMsgRef('你好', 2000)
</script>
```

## 032：Teleport（URL）

Teleport 是一种能够将我们的组件html结构移动到**指定位置**的技术。

```ts
<teleport to='body' > //to指定要移动到的位置
  <button @click="isShow = true">打开弹窗</button>
  <div class="modal" v-show="isShow">
    <h2>我是一个弹窗</h2>
    <p>我是弹窗中的一些内容</p>
    <button @click="isShow = false">关闭弹窗</button>
  </div>
</teleport>

<style scoped>
  .modal {
    position: fixed;
    top: 50%;
    left: 50%;
  }
</style>
```

## 033：Teleport（URL）

* app.component:注册全局组件

* app.config:配置对象 app.config.globalProperties.x = ? //全局属性

* app.directive:注册全局指令 app.directive('font-size', (element,{value})=>{ element.style.fontSize = value + 'px' console.log(element,value) return () => {} })

* app.mount:挂载组件

* app.unmount:卸载组件

* app.use:注册插件

## 034：要用到的插件

* vue-router：路由插件[使用连接](https://blog.csdn.net/script000/article/details/146478467?spm=1001.2014.3001.5501)

```js
 npm i vue-router
```

* axios：网络请求插件[看本文章上面的代码]

```js
 npm i axios
```

* element-plus：组件库插件:[也可按需引入](https://www.bilibili.com/video/BV1Za4y1r7KE?spm_id_from=333.788.player.switch&vd_source=83809d02a98584f58f4d607369e56a28&p=70)

```js
 npm i element-plus
```

* pinia：状态管理插件:[看本文章上面的代码]

```js
npm i pinia
```

* tinycolor2: 颜色处理插件[使用连接](https://blog.csdn.net/gitblog_00716/article/details/141042174?ops_request_misc=elastic_search_misc&request_id=729c2d53d204169b93e4587a82bb969c&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-2-141042174-null-null.142^v102^pc_search_result_base3&utm_term=tinycolor2&spm=1018.2226.3001.4187)

```js
npm i tinycolor2
```

