<template>
	<view class="page">
		<!-- 背景氛围光斑 -->
		<view class="glow glow-a"></view>
		<view class="glow glow-b"></view>

		<!-- 顶部栏：标题 + 语言切换 -->
		<view class="header">
			<view class="header-left">
				<text class="header-title">{{ tips.WiseLinkAutoRide[lang] }}</text>
				<text class="header-sub">Fleet Digital Key</text>
			</view>
			<view class="header-right">
				<picker class="lang-picker" :range="langOptions" range-key="label" :value="langIndex" @change="onLangChange">
					<text class="header-action">{{ currentLangLabel }}</text>
				</picker>
			</view>
		</view>

		<!-- 车辆信息卡：车牌主视觉 + 字段分层 -->
		<view class="profile-card">
			<view class="card-accent"></view>

			<view class="plate-block">
				<text class="plate-tag">{{ tips.PlateNo[lang] }}</text>
				<text class="plate-value">{{ vehicleInfo.plateNumber || '-' }}</text>
			</view>

			<view class="divider"></view>

			<view class="field">
				<text class="field-label">{{ tips.Brand[lang] }}</text>
				<text class="field-value">{{ vehicleBrand() }}</text>
			</view>
			<view class="field">
				<text class="field-label">{{ tips.AuthPeriod[lang] }}</text>
				<view class="period">
					<text class="period-item">{{ periodStart() }}</text>
					<text class="period-item">{{ periodEnd() }}</text>
				</view>
			</view>
			<view class="field">
				<text class="field-label">{{ tips.Remark[lang] }}</text>
				<text class="field-value">{{ vehicleRemark() }}</text>
			</view>
			<view class="field">
				<text class="field-label">{{ tips.Location[lang] }}</text>
				<text class="field-value">{{ resolvedAddress || vehicleAddress() }}</text>
			</view>
			<view class="field">
				<text class="field-label">{{ tips.LocationTime[lang] }}</text>
				<text class="field-value muted">{{ fetchedAt || '-' }}</text>
			</view>
		</view>

		<!-- 弹性留白：上部下沉，底部操作组贴底 -->
		<view class="spacer"></view>

		<!-- 车辆照片胶囊条 -->
		<view class="photo-bar" hover-class="item-tap" @tap="viewPhotos">
			<text class="photo-bar-title">{{ tips.VehiclePhotos[lang] }}</text>
			<text class="photo-bar-link">{{ tips.View[lang] }} ›</text>
		</view>

		<!-- 三个圆形控车按钮：鸣笛寻车 / 开锁 / 关锁 -->
		<view class="circle-row">
			<view class="circle-item" hover-class="item-tap" @tap="controlCar(5)">
				<view class="circle circle-honk"><view class="circle-icon icon-honk"></view></view>
				<text class="circle-label">{{ tips.FindVehicle[lang] }}</text>
			</view>
			<view class="circle-item" hover-class="item-tap" @tap="controlCar(3)">
				<view class="circle circle-unlock"><view class="circle-icon icon-unlock"></view></view>
				<text class="circle-label">{{ tips.Unlock[lang] }}</text>
			</view>
			<view class="circle-item" hover-class="item-tap" @tap="controlCar(1)">
				<view class="circle circle-lock"><view class="circle-icon icon-lock"></view></view>
				<text class="circle-label">{{ tips.Lock[lang] }}</text>
			</view>
		</view>

		<!-- 还车大胶囊按钮 -->
		<button class="return-btn" hover-class="btn-tap" @tap="goReturn">{{ tips.ReturnVehicle[lang] }}</button>

		<!-- APP 引导（弱提示）：页面底部，按设备类型给出对应商店入口，桌面端只留说明文字 -->
		<view class="app-tip">
			<text class="app-tip-text">{{ tips.AppTip[lang] }}</text>
			<text v-if="downloadText" class="app-tip-link" hover-class="item-tap" @tap="openAppStore">{{ downloadText }}</text>
		</view>
	</view>
</template>

<script>
import { u_getCarPoisitonByCode, u_operation } from '@/api'
import { tips } from '@/utils/langtips.js'
import { parseUrlParams } from '@/utils/urlParams.js'
import { LANG_OPTIONS, langIndexOf } from '@/utils/langOptions.js'

// 历史车辆照片资源域名（沿用 MCCKey）
const PHOTO_BASE = 'https://k3a.wiselink.net.cn/img/'

// APP 商店入口：按设备类型二选一（应用详情页）
const APP_URL_ANDROID = 'https://play.google.com/store/apps/details?id=net.wiselink.ride'
// iOS 用不带国家码的通用详情页，由 Apple 按用户所在区域自动跳转（避免 /cn/ 中国区限制）
const APP_URL_IOS = 'https://apps.apple.com/app/id6769990677'

export default {
	data() {
		return {
			tips,
			langOptions: LANG_OPTIONS,
			lang: 'enUs',
			linkCode: '',
			vehicleInfo: {},
			controlcode: '',
			fetchedAt: '',
			// 经纬度逆地理解析出的地址文本（按当前语言），为空时回退后端 address/坐标
			resolvedAddress: '',
			// 设备类型：android / ios，其他（桌面浏览器等）为空，不显示商店入口
			storeType: '',
			loading: false
		}
	},
	// 分享链接参数：?code=控制码；兼容根路径 query（www.xxx.com?code=xxx）
	onLoad(options = {}) {
		const params = parseUrlParams(options)
		this.linkCode = params.code || params.controlcode || ''
		this.detectStoreType()
	},
	onShow() {
		this.initLang()
		this.resolveVehicle()
	},
	computed: {
		langIndex() {
			return langIndexOf(this.lang)
		},
		currentLangLabel() {
			return this.langOptions[this.langIndex].label
		},
		// 商店入口文案：安卓显示 Google Play，iOS 显示 App Store，其他设备不显示
		downloadText() {
			if (this.storeType === 'android') return tips.GetOnPlay[this.lang]
			if (this.storeType === 'ios') return tips.GetOnAppStore[this.lang]
			return ''
		}
	},
	methods: {
		// 识别打开页面设备的系统：安卓 → Google Play，iOS/iPadOS → App Store，其他（桌面）不显示入口
		detectStoreType() {
			let platform = ''
			try {
				platform = String((uni.getSystemInfoSync() || {}).platform || '').toLowerCase()
			} catch (e) {}
			let ua = ''
			let touchPoints = 0
			if (typeof navigator !== 'undefined') {
				ua = String(navigator.userAgent || '')
				touchPoints = Number(navigator.maxTouchPoints) || 0
			}
			// iPadOS 13+ 默认「请求桌面网站」，UA 伪装成 Macintosh，需靠触点数量识别
			const isIPadOS = /macintosh/i.test(ua) && touchPoints > 1
			if (platform === 'android' || /android/i.test(ua)) {
				this.storeType = 'android'
			} else if (platform === 'ios' || /iphone|ipad|ipod/i.test(ua) || isIPadOS) {
				this.storeType = 'ios'
			} else {
				this.storeType = ''
			}
		},
		// 打开对应商店：先尝试跳转，若页面始终未被切走再判定失败并提示改用浏览器
		openAppStore() {
			const url = this.storeType === 'android' ? APP_URL_ANDROID : (this.storeType === 'ios' ? APP_URL_IOS : '')
			if (!url) return
			if (typeof window === 'undefined') {
				if (typeof plus !== 'undefined' && plus.runtime) plus.runtime.openURL(url)
				return
			}
			// 跳转成功时页面会失焦或被隐藏，据此判断是否真的离开了本页
			let jumped = false
			const onLeave = () => { jumped = true }
			const onVisibility = () => {
				if (document.visibilityState === 'hidden') jumped = true
			}
			window.addEventListener('blur', onLeave)
			window.addEventListener('pagehide', onLeave)
			document.addEventListener('visibilitychange', onVisibility)
			const cleanup = () => {
				window.removeEventListener('blur', onLeave)
				window.removeEventListener('pagehide', onLeave)
				document.removeEventListener('visibilitychange', onVisibility)
			}
			let win = null
			try {
				win = window.open(url, '_blank')
			} catch (e) {}
			// 弹窗被拦截：改为当前页跳转（页面会离开，无需再判定）
			if (!win) {
				cleanup()
				window.location.href = url
				return
			}
			// 2s 后仍停留本页，视为未跳转成功（常见于内置浏览器 WebView）
			setTimeout(() => {
				cleanup()
				if (jumped || document.visibilityState !== 'visible') return
				uni.showModal({
					title: tips.OpenInBrowserTitle[this.lang],
					content: tips.OpenInBrowserTip[this.lang],
					showCancel: false,
					confirmText: tips.Confirm[this.lang]
				})
			}, 2000)
		},
		initLang() {
			const cached = uni.getStorageSync('language')
			// 默认英文（清单第一项）；缓存非法时回退默认
			this.lang = LANG_OPTIONS[langIndexOf(cached)].value
		},
		onLangChange(e) {
			const opt = this.langOptions[e.detail.value] || this.langOptions[0]
			this.lang = opt.value
			uni.setStorageSync('language', this.lang)
			// 语言切换后自动刷新车辆信息：后端按 lang 请求头返回对应语言的品牌/备注/地址等字段，
			// 重新请求可让数据与界面文案语言一致，无需手动刷新页面
			if (this.controlcode) {
				this.fetchCarInfo(this.controlcode)
			}
			// 地址解析由 fetchCarInfo 成功回调按最新语言触发，避免与回调并发重复请求
		},
		// 车辆来源：链接控制码直连 > 空态
		async resolveVehicle() {
			if (this.linkCode) {
				this.controlcode = this.linkCode
				await this.fetchCarInfo(this.linkCode)
				return
			}
			this.vehicleInfo = {}
			this.controlcode = ''
			this.fetchedAt = ''
		},
		// 按控制码取车辆信息
		async fetchCarInfo(code) {
			try {
				const res = await u_getCarPoisitonByCode({ code })
				if (res && Number(res.code) === 1000 && res.content) {
					this.vehicleInfo = res.content
					this.fetchedAt = this.formatDateTime(new Date())
					// 拿到坐标后异步逆地理解析地址（按当前语言）
					this.resolveAddress()
				}
			} catch (e) {
				console.error('获取车辆信息失败', e)
			}
		},
		// 字段取值兼容：品牌（业务口径 = vehicleSerialName + vehicleModeName，兼容其他历史字段）
		vehicleBrand() {
			const v = this.vehicleInfo || {}
			const parts = [v.vehicleSerialName, v.vehicleModeName].filter(Boolean)
			if (parts.length) return parts.join(' ')
			return v.brand || v.model || v.carBrand || v.vehicleModel || '-'
		},
		// 兜底地址：中文优先后端简体 address（过清洗去邮编）；英/西不用后端中文地址（避免语言混杂），回退坐标文本
		vehicleAddress() {
			const v = this.vehicleInfo || {}
			if (this.lang === 'zhCn') {
				if (v.address) return this.cleanAddressText(v.address)
				return this.formatLocation(v.latitude, v.longitude)
			}
			return this.formatLocation(v.latitude, v.longitude)
		},
		// 统一清洗地址文本：去 Plus Code、邮编标签与邮编数字、首尾标点与连续逗号
		cleanAddressText(text) {
			let t = String(text || '')
			// 剥离 Plus Code 前缀（兼容空格 / 逗号分隔）
			t = t.replace(/^[A-Z0-9]{4,9}\+[A-Z0-9]{2,4}[\s,，]*/, '')
			// 删除邮编标签 + 其后数字（中文“邮政编码: 100070”、英 Postal Code、西 Código Postal 等）
			t = t.replace(/(邮政编码|邮编|Postal\s*Code|Postcode|Zip\s*Code|Código\s*Postal|C\.P\.?)\s*[:：，,\-]*\s*\d{3,9}/gi, '')
			// 删除结尾孤立邮编数字（逗号或空格分隔；锚定结尾，不误删开头门牌号）
			t = t.replace(/[,，]?\s*\d{3,9}\s*$/, '')
			// 清理首尾标点 / 空白与连续逗号、多余空格
			t = t.replace(/^[\s,，;；:：\-]+|[\s,，;；:：\-]+$/g, '').trim()
			t = t.replace(/,\s*,+/g, ',').replace(/，\s*，+/g, '，').replace(/\s{2,}/g, ' ').trim()
			return t
		},
		// 地址口径：中文直接取后端 address 字段（清洗后展示）；英/西用 lat/lng 经谷歌逆编码翻译。
		// seq 递增序号仅最新响应可写；同坐标同语言内存缓存；失败由 vehicleAddress() 兜底
		resolveAddress() {
			const v = this.vehicleInfo || {}
			// 中文：直接采用后端 address，不调用谷歌
			if (this.lang === 'zhCn') {
				this.resolvedAddress = this.cleanAddressText(v.address || '')
				return
			}
			const lat = v.latitude
			const lng = v.longitude
			if (lat === undefined || lat === null || lat === '' || lng === undefined || lng === null || lng === '') {
				this.resolvedAddress = ''
				return
			}
			// 英/西：坐标经谷歌逆编码翻译
			const langCode = this.lang === 'esEs' ? 'es' : 'en'
			const cacheKey = `${lat},${lng}|${langCode}`
			this._geoCache = this._geoCache || {}
			if (this._geoCache[cacheKey]) {
				this.resolvedAddress = this._geoCache[cacheKey]
				return
			}
			const seq = (this._geoSeq || 0) + 1
			this._geoSeq = seq
			const apply = (text) => {
				if (seq !== this._geoSeq) return
				const addr = (text || '').trim()
				this.resolvedAddress = addr
				this._geoCache[cacheKey] = addr
			}
			uni.request({
				url: `https://maps.googleapis.com/maps/api/geocode/json?latlng=${lat},${lng}&language=${langCode}&key=AIzaSyDGzLnrbvfiqdmemX8yR4CTc6n2SzjOaBM`,
				method: 'GET',
				timeout: 8000,
				success: (res) => {
					if (seq !== this._geoSeq) return
					const d = res.data
					if (res.statusCode === 200 && d && d.status === 'OK' && d.results && d.results.length) {
						const list = d.results
						// 按 address_components 精度打分选最详细结果（门牌号 > 道路/街道 > 区县 > 城市 > 国家）；
						// 邮编、Plus Code 等脏内容统一由 cleanAddressText 去除，不因含邮编而放弃详细结果
						const scoreOf = (r) => {
							const set = {}
							;(r.address_components || []).forEach(c => { (c.types || []).forEach(t => { set[t] = true }) })
							let s = 0
							if (set.street_number) s += 120
							if (set.route) s += 90
							if (set.sublocality_level_2) s += 70
							if (set.sublocality_level_1 || set.sublocality) s += 60
							if (set.administrative_area_level_3) s += 55
							if (set.locality) s += 40
							if (set.administrative_area_level_2) s += 30
							if (set.administrative_area_level_1) s += 10
							if (set.country) s += 5
							return s
						}
						let hit = list[0], best = -1
						list.forEach(r => {
							const s = scoreOf(r)
							if (s > best) { best = s; hit = r }
						})
						apply(this.cleanAddressText(hit ? hit.formatted_address : ''))
					} else {
						apply('')
					}
				},
				fail: () => {
					if (seq !== this._geoSeq) return
					apply('')
				}
			})
		},
		authPeriodText() {
			const v = this.vehicleInfo || {}
			return `${v.startDate || '-'} - ${v.endDate || '-'}`
		},
		// 授权时段拆起/止两行展示
		periodStart() {
			const v = this.vehicleInfo || {}
			return v.startDate || '-'
		},
		periodEnd() {
			const v = this.vehicleInfo || {}
			return v.endDate || '-'
		},
		// 备注：只取 bak（后端字段约定）
		vehicleRemark() {
			const v = this.vehicleInfo || {}
			const remark = v.bak
			return (remark === undefined || remark === null || remark === '') ? '-' : String(remark)
		},
		formatLocation(lat, lng) {
			if (lat === undefined || lat === null || lat === '' || lng === undefined || lng === null || lng === '') {
				return '-'
			}
			return `${lat}, ${lng}`
		},
		formatDateTime(d) {
			const p = n => String(n).padStart(2, '0')
			return `${d.getFullYear()}-${p(d.getMonth() + 1)}-${p(d.getDate())} ${p(d.getHours())}:${p(d.getMinutes())}`
		},
		// 云端远程控车：operationType 1=关锁 3=开锁 5=鸣笛寻车
		async controlCar(operationType) {
			if (!this.vehicleInfo.sn) {
				uni.showToast({ title: this.tips.NoVehicle[this.lang], icon: 'none' })
				return
			}
			if (this.loading) return
			this.loading = true
			uni.showLoading({ title: this.tips.Loading[this.lang], mask: true })
			try {
				const res = await u_operation({
					sn: this.vehicleInfo.sn,
					operationType,
					code: this.controlcode,
					_timestamp: Date.now()
				})
				uni.hideLoading()
				this.loading = false
				uni.showModal({
					title: this.tips.Tip[this.lang],
					// 业务成功（code===1000）显示本地三语文案，避免后端中文 msg 透出；失败时保留后端具体信息
					content: (res && Number(res.code) === 1000)
						? this.tips.OperateSuccess[this.lang]
						: ((res && res.msg) || this.tips.OperateSuccess[this.lang]),
					showCancel: false,
					confirmText: this.tips.Confirm[this.lang]
				})
			} catch (e) {
				uni.hideLoading()
				this.loading = false
				uni.showToast({ title: this.tips.NetError[this.lang], icon: 'none' })
			}
		},
		// 查看车辆历史照片
		viewPhotos() {
			const fields = [
				this.vehicleInfo.uploadImgUrl,
				this.vehicleInfo.uploadImgUrlTwo,
				this.vehicleInfo.uploadImgUrlThree,
				this.vehicleInfo.uploadImgUrlFour,
				this.vehicleInfo.uploadImgUrlFive
			]
			const urls = fields.filter(Boolean).map(path => PHOTO_BASE + String(path).replace(/\\/g, '/'))
			if (!urls.length) {
				uni.showToast({ title: this.tips.NoPhotos[this.lang], icon: 'none' })
				return
			}
			uni.previewImage({ urls, current: urls[0] })
		},
		// 跳转还车拍照页
		goReturn() {
			if (!this.controlcode) {
				uni.showToast({ title: this.tips.NoVehicle[this.lang], icon: 'none' })
				return
			}
			uni.navigateTo({ url: `/pages/returnPhotos/index?code=${this.controlcode}` })
		}
	}
}
</script>

<style scoped>
	.page {
		position: relative;
		overflow: hidden;
		height: 100vh;
		height: 100dvh;
		display: flex;
		flex-direction: column;
		padding: 24rpx 28rpx 28rpx;
		box-sizing: border-box;
		background: linear-gradient(165deg, #f1ecfb 0%, #eef4fb 35%, #e9f3ec 70%, #eef2fa 100%);
	}

	/* 背景氛围光斑 */
	.glow {
		position: absolute;
		border-radius: 50%;
		pointer-events: none;
	}

	.glow-a {
		top: -160rpx;
		right: -180rpx;
		width: 560rpx;
		height: 560rpx;
		background: radial-gradient(closest-side, rgba(168, 138, 214, 0.30), rgba(168, 138, 214, 0) 72%);
	}

	.glow-b {
		bottom: 220rpx;
		left: -200rpx;
		width: 520rpx;
		height: 520rpx;
		background: radial-gradient(closest-side, rgba(60, 196, 160, 0.22), rgba(60, 196, 160, 0) 72%);
	}

	.spacer {
		flex: 1;
		min-height: 16rpx;
	}

	.header {
		position: relative;
		z-index: 1;
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 16rpx 8rpx 22rpx;
	}

	.header-left {
		display: flex;
		flex-direction: column;
	}

	.header-title {
		font-size: 38rpx;
		font-weight: 600;
		color: #312d52;
		letter-spacing: 0.5rpx;
	}

	.header-sub {
		font-size: 22rpx;
		color: #8a85ab;
		margin-top: 8rpx;
		letter-spacing: 1rpx;
	}

	.header-right {
		display: flex;
		align-items: center;
		gap: 16rpx;
	}

	.header-action {
		font-size: 26rpx;
		color: #5b5578;
		padding: 10rpx 22rpx;
		border: 1rpx solid #dfd9f0;
		border-radius: 28rpx;
		background: #ffffff;
		line-height: 1.4;
		box-shadow: 0 4rpx 12rpx rgba(60, 50, 120, 0.06);
	}

	.lang-picker {
		display: inline-flex;
		align-items: center;
	}

	/* 车辆信息卡：顶部渐变装饰条 + 信息分层 */
	.profile-card {
		position: relative;
		z-index: 1;
		overflow: hidden;
		margin-top: 14rpx;
		background: #ffffff;
		border: 1rpx solid #e4ddf4;
		border-radius: 32rpx;
		padding: 30rpx 32rpx 28rpx;
		display: flex;
		flex-direction: column;
		box-shadow: 0 14rpx 34rpx rgba(60, 50, 120, 0.08);
	}

	.card-accent {
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		height: 8rpx;
		background: linear-gradient(90deg, #a88ad6, #7fcfb2);
	}

	/* 车牌主视觉 */
	.plate-block {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: 10rpx;
	}

	.plate-tag {
		display: inline-flex;
		align-items: center;
		padding: 6rpx 16rpx;
		border-radius: 10rpx;
		background: rgba(168, 138, 214, 0.14);
		color: #8b6cc2;
		font-size: 20rpx;
		letter-spacing: 2rpx;
	}

	.plate-value {
		font-size: 40rpx;
		font-weight: 700;
		color: #2e2a4e;
		letter-spacing: 1rpx;
		word-break: break-all;
	}

	.divider {
		height: 1rpx;
		background: #eef0f8;
		margin: 20rpx 0;
	}

	/* 字段行：左标签 + 右值 */
	.field {
		display: flex;
		align-items: flex-start;
		gap: 28rpx;
		margin-bottom: 20rpx;
	}

	.field:last-child {
		margin-bottom: 0;
	}

	.field-label {
		flex-shrink: 0;
		width: 170rpx;
		font-size: 22rpx;
		color: #a29cc2;
		letter-spacing: 1rpx;
		line-height: 1.6;
		padding-top: 4rpx;
	}

	.field-value {
		flex: 1;
		font-size: 30rpx;
		color: #2e2a4e;
		font-weight: 500;
		line-height: 1.6;
		word-break: break-all;
	}

	.field-value.muted {
		color: #8a85ab;
		font-size: 26rpx;
		font-weight: 400;
	}

	/* 授权时段：起止两行 */
	.period {
		flex: 1;
		display: flex;
		flex-direction: column;
		gap: 8rpx;
	}

	.period-item {
		font-size: 28rpx;
		color: #2e2a4e;
		font-weight: 500;
		line-height: 1.5;
		word-break: break-all;
	}

	/* 车辆照片淡绿胶囊条 */
	.photo-bar {
		position: relative;
		z-index: 1;
		margin-bottom: 22rpx;
		display: flex;
		justify-content: space-between;
		align-items: center;
		background: linear-gradient(90deg, #f3fbf6, #f2f6fd);
		border: 1rpx solid #dfeee5;
		border-radius: 40rpx;
		padding: 24rpx 32rpx;
		box-shadow: 0 8rpx 20rpx rgba(60, 50, 120, 0.06);
	}

	.photo-bar-title {
		font-size: 28rpx;
		color: #4a4569;
	}

	.photo-bar-link {
		font-size: 28rpx;
		color: #0e9f8a;
		font-weight: 500;
	}

	/* 圆形控车按钮 */
	.circle-row {
		position: relative;
		z-index: 1;
		margin-bottom: 22rpx;
		display: flex;
		justify-content: space-around;
	}

	.circle-item {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 14rpx;
	}

	.circle {
		width: 126rpx;
		height: 126rpx;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		box-shadow: 0 12rpx 26rpx rgba(60, 50, 120, 0.16);
	}

	.circle-honk {
		background: linear-gradient(135deg, #1fd6b2, #0d9e8a);
	}

	.circle-unlock {
		background: linear-gradient(135deg, #f79a6f, #df542e);
	}

	.circle-lock {
		background: linear-gradient(135deg, #93a9c6, #5a76a0);
	}

	.circle-icon {
		width: 58rpx;
		height: 58rpx;
		background-size: contain;
		background-repeat: no-repeat;
		background-position: center;
	}

	.icon-honk {
		background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='white'><path d='M3 9v6h4l5 5V4L7 9H3zm13.5 3a4.5 4.5 0 0 0-2.5-4v8a4.5 4.5 0 0 0 2.5-4zM14 3.2v2.1a7 7 0 0 1 0 13.4v2.1a9 9 0 0 0 0-17.6z'/></svg>");
	}

	.icon-unlock {
		background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='white'><path d='M12 17c1.1 0 2-.9 2-2s-.9-2-2-2-2 .9-2 2 .9 2 2 2zm6-9h-1V6c0-2.76-2.24-5-5-5S7 3.24 7 6h1.9c0-1.71 1.39-3.1 3.1-3.1 1.71 0 3.1 1.39 3.1 3.1v2H6c-1.1 0-2 .9-2 2v10c0 1.1.9 2 2 2h12c1.1 0 2-.9 2-2V10c0-1.1-.9-2-2-2zm0 12H6V10h12v10z'/></svg>");
	}

	.icon-lock {
		background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='white'><path d='M12 2a5 5 0 0 0-5 5v3H6a2 2 0 0 0-2 2v7a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-7a2 2 0 0 0-2-2h-1V7a5 5 0 0 0-5-5zm-3 8V7a3 3 0 1 1 6 0v3H9zm3 5a1.6 1.6 0 0 0-1 2.9V21h2v-1.1A1.6 1.6 0 0 0 12 15z'/></svg>");
	}

	.circle-label {
		font-size: 24rpx;
		color: #494465;
	}

	/* 还车大胶囊按钮（浅香槟金） */
	.return-btn {
		position: relative;
		z-index: 1;
		margin-bottom: 10rpx;
		width: 100%;
		box-sizing: border-box;
		height: 88rpx;
		line-height: 88rpx;
		border-radius: 44rpx;
		background: linear-gradient(90deg, #eed189, #d2a24c);
		color: #ffffff;
		font-size: 32rpx;
		font-weight: 600;
		border: none;
		box-shadow: 0 12rpx 26rpx rgba(210, 162, 76, 0.25);
	}

	.return-btn::after {
		border: none;
	}

	.btn-tap {
		opacity: 0.85;
	}

	.item-tap {
		opacity: 0.85;
	}

	/* APP 引导：底部轻提示条，左侧渐变细条呼应信息卡装饰，弱对比不抢主操作 */
	.app-tip {
		position: relative;
		z-index: 1;
		margin-top: 14rpx;
		padding: 16rpx 22rpx 14rpx 26rpx;
		border-radius: 18rpx;
		background: rgba(255, 255, 255, 0.55);
		border: 1rpx solid rgba(226, 219, 242, 0.9);
		display: flex;
		flex-direction: column;
		gap: 8rpx;
		overflow: hidden;
	}

	.app-tip::before {
		content: '';
		position: absolute;
		left: 0;
		top: 0;
		bottom: 0;
		width: 4rpx;
		background: linear-gradient(180deg, #a88ad6, #7fcfb2);
	}

	.app-tip-text {
		font-size: 22rpx;
		line-height: 1.6;
		color: #9a94b8;
		letter-spacing: 0.2rpx;
	}

	/* 下载入口做成小胶囊，扩大可点击热区（约 60rpx 高）；长文案时自适应不溢出 */
	.app-tip-link {
		align-self: flex-end;
		max-width: 100%;
		margin-top: 2rpx;
		padding: 12rpx 28rpx;
		border-radius: 26rpx;
		background: rgba(168, 138, 214, 0.12);
		border: 1rpx solid rgba(168, 138, 214, 0.26);
		color: #6f5fa8;
		font-size: 24rpx;
		line-height: 1.5;
		letter-spacing: 0.3rpx;
		text-align: center;
		white-space: normal;
	}
</style>
