比较喜欢用实例表达用法，上传的有关于这个的实例，当时自己在网上找一些实例，没找到，懵懂，然后就开始自己写了
下面是实例的一段
重要的代码我拉出来了

<input v-model="firstName">
<div>{{fullName}}</div>

vm.$watch('firstName', function (val) {
  this.fullName = val + ' ' + this.lastName
})
这个是用来观察firstName变化，从而fullName也跟着变化

定义解释我就不贴了，这个讲的还是很多
