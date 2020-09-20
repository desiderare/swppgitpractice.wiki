<details>
<div markdown="1">
<summary>#### `/iae/(bbox)/color`</summary>
<div markdown="1">
##### Description
* Todo
  * 이미지의 대표색상을 JSON 형태로 반환
  * 감지된 오브젝트 전부 + 전체 이미지에 대하여 bbox와 함께 대표색상 정보가 JSON 형태로 반환
  * distance가 낮을수록 더 가까운 색상을 찾았다는 의미이며, percent가 높을수록 이미지에서 차지하는 비율이 많음.
  * 쇼핑 팔레트 18색을 사용 [c.f., 18색 정보](https://oss.navercorp.com/VisualSearch/image-attribute-extraction/blob/master/src/attribute/proxy/palette/shopping.json)
##### GET 
|method|parameters|explanation|
|---|---|---|
|GET|token, url|토큰과 사진 url 입력 |

##### POST 
|method|parameters|explanation|
|---|---|---|
|POST|image, token|이미지 바이너리와 토큰|
</div>
<details>