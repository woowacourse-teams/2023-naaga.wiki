# 기술 스택
* MVVM or MVP
* [Kakao Login](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api)
* [Kakao Map](https://apis.map.kakao.com/android/guide/)
* [Retrofit](https://square.github.io/retrofit/)
* [Lottie](https://github.com/airbnb/lottie-android/)
<br>

# sdk 버전
* minSdk: Android 10(API수준 29)
<br>

# 코드 컨벤션
## Resource Naming Convention
### ID
_prefix_where_description_
```
ex)
tv_home_title
et_myPage_nickName
```
View | Prefix
-- | --
TextView | tv
ImageView | iv
EditText | et
ContraintLayout | cl
RecyclerView | rv
ScrollView | sv
NestedScrollView | nsv
CheckBox | cb
Switch | switch
Progressbar | pb
... | ...
<br>

### Drawable
```
ex)
ic_home
img_profile
rect_whiteffffff_radius20_stroke3
oval_black000000
```
Drawable | Naming
-- | --
Icon | ic_description
Image | img_description
Shape | shape_color_radius_stroke
<br>

### Dimension
what_description
```
margin_large
margin_medium
padding_small
```
<br>

### Strings
의논 필요