# 等高線內插 Contour Interpolation

由散佈取樣點以 IDW 或普通克利金（ordinary kriging）估計連續曲面，再以 marching squares 抽取等高線。

## 功能
- IDW（可調次方，精確通過取樣點）與普通克利金（權重和為 1）
- 球型／指數型／高斯型變異函數，range 與 nugget 可調，地形形狀明顯改變
- Marching squares 等高線（含鞍點雙線段處理）、高度色階底圖
- 點按地圖新增取樣點、種子重生、加入山峰

## 免責聲明
非營利教育用途，教學示意，示範資料。內插結果不可作為測量、工程或防災依據。
