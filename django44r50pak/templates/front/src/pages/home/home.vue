<template>
	<div class="home-preview" :style='{"margin":"0px auto","flexWrap":"wrap","flexDirection":"row","background":"none","display":"flex","width":"100%","justifyContent":"center"}'>




		
		<!-- 新闻资讯 -->
		<div id="animate_newsnews" class="news animate__animated" :style='{"width":"100%","padding":"0","margin":"0 0 10px","backgroundAttachment":"fixed","background":"url(http://codegen.caihongy.cn/20231004/c110df0d04d245e896879bcfb8a4503f.png) no-repeat center top / cover","order":"2"}'>
			<div class="title" :style='{"width":"auto","padding":"0px 10%","margin":"40px auto 10px","textAlign":"left","background":"none","height":"60px"}'>
				<span :style='{"color":"#4a576a","fontSize":"40px","fontWeight":"500"}'>公告信息</span>
			</div>
		
		<div v-if="newsList.length" class="list list20 index-pv1" :style='{"padding":"0 0px","color":"#999","flexWrap":"wrap","background":"none","display":"flex","width":"100%","fontSize":"14px","height":"auto"}'>
		  <div v-for="(item,index) in newsList" :key="index"  @click="toDetail('newsDetail', item)" class="list-item animation-box">
		    <div :style='{"border":"1px solid red","width":"280px","padding":"10px","overflow":"hidden","display":"none","height":"200px"}' class="img-box">
				<img :style='{"width":"100%","objectFit":"cover","display":"block","height":"100%"}' :src="baseUrl + item.picture" class="image">
			</div>
		    <div :style='{"width":"100%","padding":"0 0 0 0px","overflow":"hidden","display":"block","height":"auto"}' class="item-info">
		      <div :style='{"width":"100%","padding":"0 0px 0 0"}'>
				<div class="title">{{item.title}}</div>
		        <div :style='{"padding":"0 10px","borderColor":"red","top":"22px","borderWidth":"0 0 0px 0","position":"absolute","right":"10%","borderStyle":"solid"}' class="time">
		          <span class="icon iconfont icon-shijian21"></span>
		          <span class="text">{{item.addtime}}</span>
		        </div>
		        <div :style='{"padding":"0 0px","borderColor":"red","margin":"0 10px 0 0","borderStyle":"solid","borderWidth":"0 0 0px 0","display":"inline-block"}' class="publisher">
		          <span class="icon iconfont icon-geren16"></span>
		          <span class="text">{{item.name}}</span>
		        </div>
		        <div :style='{"padding":"0 0px","borderColor":"red","margin":"0 10px 0 0","borderStyle":"solid","borderWidth":"0 0 0px 0","display":"inline-block"}' class="like">
		          <span class="icon iconfont icon-zan10"></span>
		          <span class="text">{{item.thumbsupnum}}</span>
		        </div>
		        <div :style='{"padding":"0 0px","borderColor":"red","margin":"0 10px 0 0","borderStyle":"solid","borderWidth":"0 0 0px 0","display":"inline-block"}' class="collect">
		          <span class="icon iconfont icon-shoucang10"></span>
		          <span class="text">{{item.storeupnum}}</span>
		        </div>
		        <div :style='{"padding":"0 0px","margin":"0 10px 0 0","display":"inline-block"}' class="view">
		          <span class="icon iconfont icon-chakan9"></span>
		          <span class="text">{{item.clicknum}}</span>
		        </div>
		      </div>
		      <div class="desc">{{item.introduction}}</div>
		    </div>
		  </div>
		</div>
		<div @click="moreBtn('news')" :style='{"border":"1px solid #eccc19","cursor":"pointer","margin":"0px 0 60px 10%","textAlign":"center","background":"none","display":"block","width":"160px","lineHeight":"50px"}'>
			<span :style='{"color":"#daba0a","fontSize":"18px"}'>VIEW MORE</span>
			<i :style='{"color":"#daba0a","fontSize":"16px","display":"none"}' class="icon iconfont icon-jiantou09"></i>
		</div>
	</div>
	<!-- 新闻资讯 -->
<!-- 商品推荐 -->
<div id="animate_recommendxuexiziliao" class="recommend animate__animated" :style='{"padding":"0","margin":"20px 10% 20px","borderColor":"#ddd","background":"#fff","borderWidth":"0px 0","flex":"1","width":"80%","position":"relative","borderStyle":"solid","order":"1"}'>
    <div class="title" :style='{"width":"100%","margin":"30px auto","textAlign":"left","background":"#fff","height":"60px"}'>
		<span :style='{"padding":"0px 0 0","fontSize":"40px","color":"#4a576a","fontWeight":"500","display":"block"}'>学习资料推荐</span>
	</div>
	<div v-if="xuexiziliaoRecommend.length" class="list list12 index-pv1 list12xuexiziliao" :style='{"padding":"0","alignItems":"space-between","flexWrap":"wrap","background":"none","display":"flex","width":"100%","height":"auto"}'>
	  <div class="list" :style='{"margin":"0px 0","flexWrap":"wrap","flex":"1","background":"none","display":"flex","justifyContent":"space-between","height":"auto"}'>
	    <div :style='{"cursor":"pointer","width":"30%","margin":"0 0 60px","overflow":"hidden","position":"relative","height":"auto"}' class="item list-item animation-box" v-for="item,index in xuexiziliaoRecommend" :key="index" @click="toDetail('xuexiziliaoDetail', item)">
			<img :name="item.id" :style='{"width":"100%","objectFit":"cover","display":"block","clipPath":"polygon(0% 15%, 15% 0%, 85% 0%, 100% 15%, 100% 100%, 85% 100%, 15% 100%, 0 100%)","height":"220px"}' v-if="preHttp(item.ziliaofengmian)" :src="item.ziliaofengmian.split(',')[0]" alt="" />
			<img :name="item.id" :style='{"width":"100%","objectFit":"cover","display":"block","clipPath":"polygon(0% 15%, 15% 0%, 85% 0%, 100% 15%, 100% 100%, 85% 100%, 15% 100%, 0 100%)","height":"220px"}' v-else :src="baseUrl + (item.ziliaofengmian?item.ziliaofengmian.split(',')[0]:'')" alt="" />
			<div class="line1" :style='{"padding":"0 30px","borderColor":"#ddd","overflow":"hidden","whiteSpace":"nowrap","color":"#4a576a","borderWidth":"0 0 0px","background":"#fff","width":"100%","lineHeight":"50px","fontSize":"18px","textOverflow":"ellipsis","borderStyle":"solid"}'>{{item.ziliaomingcheng}}</div>
			<div class="line1" :style='{"padding":"0 30px","borderColor":"#ddd","overflow":"hidden","whiteSpace":"nowrap","color":"#4a576a","borderWidth":"0 0 0px","background":"#fff","width":"100%","lineHeight":"50px","fontSize":"18px","textOverflow":"ellipsis","borderStyle":"solid"}'>{{item.ziliaoleixing}}</div>
	    </div>
	  </div>
	</div>
	<div @click="moreBtn('xuexiziliao')" :style='{"border":"1px solid #eccc19","cursor":"pointer","margin":"30px auto","top":"10px","textAlign":"center","background":"none","display":"block","width":"130px","lineHeight":"36px","position":"absolute","right":"0"}'>
		<span :style='{"color":"#daba0a","fontSize":"16px"}'>VIEW MORE</span>
		<i :style='{"color":"#daba0a","fontSize":"16px","display":"none"}' class="icon iconfont icon-jiantou09"></i>
	</div>
</div>
<!-- 商品推荐 -->
</div>
</template>

<script>
import 'animate.css'
import Swiper from "swiper";

  export default {
    //数据集合
    data() {
      return {
        baseUrl: '',
        newsList: [],
        xuexiziliaoRecommend: [],





      }
    },
    created() {
		this.baseUrl = this.$config.baseUrl;
		this.getNewsList();
		this.getList();
    },
	mounted() {
		window.addEventListener('scroll', this.handleScroll)
		setTimeout(()=>{
			this.handleScroll()
		},100)
		
		this.swiperChanges()
	},
	beforeDestroy() {
	  window.removeEventListener('scroll', this.handleScroll)
	},
    //方法集合
    methods: {
		swiperChanges() {
			setTimeout(()=>{
			},750)
		},
		recommendIndexClick12(index, name) {
			this['recommendIndex12' + name] = index
			this.getList()
			
			document.querySelectorAll('.recommend .list12' + name + ' .list .item').forEach(el => {
			  el.classList.remove("active")
			})
			setTimeout(() => {
			  document.querySelectorAll('.recommend .list12' + name + ' .list .item').forEach(el => {
			    el.classList.add("active")
			  })
			}, 1);
		},


		handleScroll() {
			let arr = [
				{id:'search',css:'animate__fadeInUp'},
				{id:'about',css:'animate__fadeInRight'},
				{id:'system',css:'animate__fadeInLeft'},
				{id:'animate_recommendxuexiziliao',css:'animate__fadeInLeftBig'},
				{id:'animate_newsnews',css:'animate__fadeInUp'},
				{id:'msgs',css:'animate__fadeInUp'},
				{id:'friendly',css:'animate__fadeInUp'}
			]
			
			for (let i in arr) {
				let doc = document.getElementById(arr[i].id)
				if (doc) {
					let top = doc.offsetTop
					let win_top = window.innerHeight + window.pageYOffset
					// console.log(top,win_top)
					if (win_top > top && doc.classList.value.indexOf(arr[i].css) < 0) {
						// console.log(doc)
						doc.classList.add(arr[i].css)
					}
				}
			}
		},
      preHttp(str) {
          return str && str.substr(0,4)=='http';
      },
		getNewsList() {
			let data = {
				page: 1,
				limit: 3,
                sort: 'addtime',
				order: 'desc'
			}
			this.$http.get('news/list', {params: data}).then(res => {
				if (res.data.code == 0) {
					this.newsList = res.data.data.list;
					
					
				}
			});
		},
		getList() {
			let autoSortUrl = "";
			let data = {}
          autoSortUrl = "xuexiziliao/autoSort";
			data = {
				page: 1,
				limit: 6,
			}
			this.$http.get(autoSortUrl, {params: data}).then(res => {
				if (res.data.code == 0) {
					this.xuexiziliaoRecommend = res.data.data.list;
					
					
					// 商品列表样式五
					
				}
			});
			
		},
		toDetail(path, item) {
			this.$router.push({path: '/index/' + path, query: {id: item.id}});
		},
		moreBtn(path) {
			this.$router.push({path: '/index/' + path});
		}
    }
  }
</script>

<style rel="stylesheet/scss" lang="scss" scoped>
	.home-preview {
		// -------- search --------
		.search .select /deep/ .el-input__inner {
			border: 0px solid #ddd;
			border-radius: 2px;
			padding: 0 30px 0 10px;
			box-shadow: 0 0 0px rgba(64, 158, 255, .3);
			outline: none;
			color: rgba(64, 158, 255, 1);
			width: 180px;
			font-size: 14px;
			height: 32px;
		}
		
		.search .input /deep/ .el-input__inner {
			border-radius: 2px;
			padding: 0 10px;
			color: rgba(64, 158, 255, 1);
			width: 280px;
			font-size: 14px;
			border-color: #ddd;
			border-width: 0px;
			border-style: solid;
			height: 32px;
		}
		// -------- search --------
		.recommend {
			.list3 .swiper-button-prev {
				left: 10px;
				right: auto;
			}
			
			.list3 .swiper-button-prev::after {
				color: rgb(64, 158, 255);
			}
			
			.list3 .swiper-button-next {
				left: auto;
				right: 10px;
			}
			
			.list3 .swiper-button-next::after {
				color: rgb(64, 158, 255);
			}
			
			.list5 .swiper-button-prev {
				left: 10px;
				right: auto;
			}
			
			.list5 .swiper-button-prev::after {
				color: rgb(64, 158, 255);
        }
        
        .list5 .swiper-button-next {
				left: auto;
				right: 10px;
			}
			
			.list5 .swiper-button-next::after {
				color: rgb(64, 158, 255);
			}
			
			.list5 {
				.swiper-slide-prev {
					position: relative;
					z-index: 3;
				}
		
				.swiper-slide-next {
					position: relative;
					z-index: 3;
				}
		
				.swiper-slide-active {
					position: relative;
					z-index: 5;
				}
			}
			
			.index-pv1 .animation-box {
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
				z-index: initial;
			}
			
			.index-pv1 .animation-box:hover {
				box-shadow: 0px 0px 0px 0px #e7e7e7;
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
				-webkit-perspective: 1000px;
				perspective: 1000px;
				transition: 0.3s;
				z-index: 1;
			}
			
			.index-pv1 .animation-box img {
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
			}
			
			.index-pv1 .animation-box img:hover {
				transform: rotate(0deg) scale(0.98) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
				-webkit-perspective: 1000px;
				perspective: 1000px;
				transition: 0.3s;
			}
		}
		
		.news {
			.list3 .swiper-button-prev {
				left: 10px;
				right: auto;
			}
			
			.list3 .swiper-button-prev::after {
				color: rgb(64, 158, 255);
			}
			
			.list3 .swiper-button-next {
				left: auto;
				right: 10px;
			}
			
			.list3 .swiper-button-next::after {
				color: rgb(64, 158, 255);
			}
			
			.list6 .swiper-button-prev {
				left: 10px;
				right: auto;
			}
			
			.list6 .swiper-button-prev::after {
				color: rgb(64, 158, 255);
			}
			
			.list6 .swiper-button-next {
				left: auto;
				right: 10px;
			}
			
			.list6 .swiper-button-next::after {
				color: rgb(64, 158, 255);
			}
			
			.index-pv1 .animation-box {
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
				z-index: initial;
			}
			
			.index-pv1 .animation-box:hover {
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
				-webkit-perspective: 1000px;
				perspective: 1000px;
				transition: 0.3s;
				z-index: 1;
			}
			
			.index-pv1 .animation-box img {
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
			}
			
			.index-pv1 .animation-box img:hover {
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
				-webkit-perspective: 1000px;
				perspective: 1000px;
				transition: 0.3s;
			}
		}
	
		.lists {
			.list3 .swiper-button-prev {
				left: 10px;
				right: auto;
			}
			
			.list3 .swiper-button-prev::after {
				color: rgb(64, 158, 255);
			}
			
			.list3 .swiper-button-next {
				left: auto;
				right: 10px;
        }
        
        .list3 .swiper-button-next::after {
				color: rgb(64, 158, 255);
			}
			
			.list5 .swiper-button-prev {
				left: 10px;
				right: auto;
			}
			
			.list5 .swiper-button-prev::after {
				color: rgb(64, 158, 255);
			}
			
			.list5 .swiper-button-next {
            left: auto;
            right: 10px;
			}
			
			.list5 .swiper-button-next::after {
				color: rgb(64, 158, 255);
			}
			
			.list5 {
				.swiper-slide-prev {
					position: relative;
					z-index: 3;
				}
		
				.swiper-slide-next {
					position: relative;
					z-index: 3;
				}
		
				.swiper-slide-active {
					position: relative;
					z-index: 5;
				}
			}
			
			.index-pv1 .animation-box {
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
				z-index: initial;
			}
			
			.index-pv1 .animation-box:hover {
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
				-webkit-perspective: 1000px;
				perspective: 1000px;
				transition: 0.3s;
				z-index: 1;
			}
			
			.index-pv1 .animation-box img {
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
			}
			
			.index-pv1 .animation-box img:hover {
				transform: rotate(0deg) scale(1) skew(0deg, 0deg) translate3d(0px, 0px, 0px);
				-webkit-perspective: 1000px;
				perspective: 1000px;
				transition: 0.3s;
			}
		}
	}
	





	.home-preview .news .list20 .list-item {
				cursor: pointer;
				padding: 20px 10%;
				margin: 0 0 40px;
				background: none;
				display: flex;
				width: 100%;
				font-size: 0;
				position: relative;
				height: auto;
			}
	
	.home-preview .news .list20 .list-item:hover {
				background: #eccc19;
			}
	
	.home-preview .news .list20 .list-item .title {
				padding: 0 0px;
				color: #4b4b4b;
				font-size: 24px;
				border-color: red;
				border-width: 0 0 0px 0;
				line-height: 36px;
				border-style: solid;
			}
	
	.home-preview .news .list20 .list-item:hover .title {
				color: #fff;
			}
	
	.home-preview .news .list20 .list-item .time .icon {
				margin: 0 2px 0 0;
				color: inherit;
				display: none;
				font-size: 14px;
				line-height: 28px;
			}
	.home-preview .news .list20 .list-item:hover .time .icon {
				color: #fff;
			}
	.home-preview .news .list20 .list-item .time .text {
				color: inherit;
				font-size: 14px;
				line-height: 28px;
			}
	.home-preview .news .list20 .list-item:hover .time .text {
				color: #fff;
			}
	
	.home-preview .news .list20 .list-item .publisher .icon {
				margin: 0 2px 0 0;
				color: inherit;
				font-size: 14px;
				line-height: 28px;
			}
	.home-preview .news .list20 .list-item:hover .publisher .icon {
				color: #fff;
			}
	.home-preview .news .list20 .list-item .publisher .text {
				color: inherit;
				font-size: 14px;
				line-height: 28px;
			}
	.home-preview .news .list20 .list-item:hover .publisher .text {
				color: #fff;
			}
	
	.home-preview .news .list20 .list-item .like .icon {
				margin: 0 2px 0 0;
				color: inherit;
				font-size: 14px;
				line-height: 28px;
			}
	.home-preview .news .list20 .list-item:hover .like .icon {
				color: #fff;
			}
	.home-preview .news .list20 .list-item .like .text {
				color: inherit;
				font-size: 14px;
				line-height: 28px;
			}
	.home-preview .news .list20 .list-item:hover .like .text {
				color: #fff;
			}
	
	.home-preview .news .list20 .list-item .collect .icon {
				margin: 0 2px 0 0;
				color: inherit;
				font-size: 14px;
				line-height: 28px;
			}
	.home-preview .news .list20 .list-item:hover .collect .icon {
				color: #fff;
			}
	.home-preview .news .list20 .list-item .collect .text {
				color: inherit;
				font-size: 14px;
				line-height: 28px;
			}
	.home-preview .news .list20 .list-item:hover .collect .text {
				color: #fff;
			}
	
	.home-preview .news .list20 .list-item .view .icon {
				margin: 0 2px 0 0;
				color: inherit;
				font-size: 14px;
				line-height: 28px;
			}
	.home-preview .news .list20 .list-item:hover .view .icon {
				color: #fff;
			}
	.home-preview .news .list20 .list-item .view .text {
				color: inherit;
				font-size: 14px;
				line-height: 28px;
			}
	.home-preview .news .list20 .list-item:hover .view .text {
				color: #fff;
			}
	
	.home-preview .news .list20 .list-item .desc {
				overflow: hidden;
				color: #757575;
				width: 100%;
				font-size: 16px;
				line-height: 30px;
				height: 60px;
			}
	.home-preview .news .list20 .list-item:hover .desc {
				color: #fff;
			}


	.home-preview .recommend .list12 .tab .item {
				cursor: pointer;
				border: 0;
				padding: 0 10px;
				margin: 0 0 20px;
				color: #333;
				width: 100%;
				font-size: 18px;
				line-height: 50px;
			}
	
	.home-preview .recommend .list12 .tab .item:hover {
				color: #fff;
				background: #eccc19;
				border-color: #F5BB00;
				border-width: 0 0 0px 0;
				border-style: solid;
			}
	
	.home-preview .recommend .list12 .tab .item.active {
				color: #fff;
				background: #eccc19;
				border-color: #F5BB00;
				border-width: 0 0 0px 0;
				border-style: solid;
			}
	
	.home-preview .recommend .list12 .tab .more {
				cursor: pointer;
				padding: 0px 10px;
				margin: 0 10px;
				color: #666;
				background: #fff;
				display: none;
				line-height: 44px;
				align-items: center;
			}
	
	.home-preview .recommend .list12 .tab .more:hover {
				color: red;
			}
	
	.home-preview .recommend .list12 .item.active {
	  animation-name: mymove;
	
	  &:nth-of-type(1) {
	    animation-duration: 1s;
	  }
	  &:nth-of-type(2) {
	    animation-duration: 1.2s;
	  }
	  &:nth-of-type(3) {
	    animation-duration: 1.4s;
	  }
	  &:nth-of-type(4) {
	    animation-duration: 1.6s;
	  }
	  &:nth-of-type(5) {
	    animation-duration: 1.8s;
	  }
	  &:nth-of-type(6) {
	    animation-duration: 2s;
	  }
	}
	
	@keyframes mymove
	{
		from {top: 320px;}
		to {top: 0;}
	}



	.home-preview .lists .list17 .item .image {
				clip-path: polygon(0% 15%, 15% 0%, 85% 0%, 100% 15%, 100% 100%, 85% 100%, 15% 100%, 0 100%);
				object-fit: cover;
				display: block;
				width: 100%;
				transition: 0.3s;
				height: 100%;
			}

	.home-preview .lists .list17 .item:hover .image {
				transform: scale(1);
			}
	
	.home-preview .lists .list17 .item .content {
				padding: 0px;
				overflow: hidden;
				left: 0;
				bottom: -40px;
				background: rgba(236,204,25,.9);
				display: flex;
				width: 100%;
				align-items: center;
				position: absolute;
				transition: 0.3s;
				height: 40px;
			}
	
	.home-preview .lists .list17 .item:hover .content {
				bottom: 0;
			}
</style>
