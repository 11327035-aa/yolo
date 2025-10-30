# 學習使用YOLOv5 模型訓練與測試流程說明

參考資料:https://makerpro.cc/2020/02/use-google-colab-to-train-yolo/

後來發現資料集不好導入所以參考:https://blog.csdn.net/Mr_Wanderer/article/details/119521955

## 第一步：檢查 GPU 環境

**點選上方選單：執行階段 → 變更執行階段類型**

**將「硬體加速器」選為 GPU，然後按「儲存」。**

<img width="697" height="634" alt="1" src="https://github.com/user-attachments/assets/0e019afb-1944-416f-b361-412bdcb89663" />

<img width="955" height="552" alt="2" src="https://github.com/user-attachments/assets/dc3c253a-23e1-426b-802d-0441dcc93ab2" />


說明：

這行指令用來確認目前執行環境是否有 GPU，以及 GPU 的型號與記憶體使用狀況。
如果顯示出例如「Tesla T4」或「A100」代表可以使用 GPU 加速訓練。

## 第二步：下載 YOLOv5 原始碼並安裝依賴

說明：

- 從 GitHub 上複製 YOLOv5 官方原始碼。

- 切換工作目錄到 yolov5 資料夾。

- 安裝 YOLOv5 所需的 Python 套件，例如 torch、opencv-python、matplotlib 等。

<img width="1572" height="743" alt="3" src="https://github.com/user-attachments/assets/b0dfeb93-0351-4825-b30d-d8dc2b9ba19d" />

## 第三步：查看訓練資料設定檔

說明：

這行會顯示 data/coco128.yaml 內容，這是一個小型測試資料集（COCO128），
裡面包含了訓練與驗證影像路徑，以及類別名稱設定。
這通常用於快速測試 YOLOv5 是否能正常訓練。

<img width="348" height="711" alt="4" src="https://github.com/user-attachments/assets/315d7043-0ed6-4cad-a17a-810f89d2b9ea" />

## 第四步：開始訓練模型

說明：
這段程式是進行 YOLOv5 模型訓練，參數意義如下：

- --data：指定資料集設定檔。

- --cfg：選擇模型結構（這裡是 YOLOv5s）。

- --weights：載入預訓練權重（加速收斂）。

- --epochs：訓練回合數（這裡設定為 3 回合，用於快速測試）。

- --batch-size：一次訓練多少張圖片（16 表示每批 16 張）。

<img width="1267" height="712" alt="5" src="https://github.com/user-attachments/assets/ef8612de-2d75-4a37-8a33-41212609abc1" />

訓練完成後，模型會儲存在 runs/train/exp/資料夾內。

## 第五步：使用訓練好的模型進行影像偵測

說明：

這行指令會載入訓練成果 (best.pt) 並對資料夾 data/images 裡的圖片進行物件偵測。
YOLOv5 會在 runs/detect/exp/ 資料夾中輸出標記好的結果影像。

<img width="1767" height="278" alt="6" src="https://github.com/user-attachments/assets/f41ca355-1dfa-4b9f-9105-ddbcc4c964df" />


## 最後一步:顯示偵測結果圖片

說明：

- 使用 IPython.display.Image 可以在 Jupyter Notebook 中直接顯示圖片結果。

- 預設範例是 bus.jpg，你也可以換成自己想要顯示的圖片。

<img width="517" height="81" alt="7" src="https://github.com/user-attachments/assets/a55bc0e7-b741-4a42-aab5-7f4d4148c61f" />

### 輸出圖片:

![bus](https://github.com/user-attachments/assets/47338171-a90f-4c31-a9f0-369749f4b798)

[完整流程總結]

1. 確認 GPU 是否可用

2. 下載 YOLOv5 原始碼並安裝依賴

3. 查看訓練資料設定檔

4. 開始模型訓練

5. 使用訓練後的模型進行物件偵測

6. 顯示或更換輸出結果圖片

