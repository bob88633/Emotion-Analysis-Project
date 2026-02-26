本專案利用 Hugging Face Transformers 庫，針對 dair-ai/emotion 資料集進行深度學習模型微調（Fine-tuning），實現精確的文字情緒分類（包含喜悅、悲傷、憤怒等 6 種情緒）。

心得
在本專案中，我不僅完成了基本的模型訓練，還針對運算效率與效能評估進行了優化：

多模型效能對比：同時微調了 BERT-base-uncased 與輕量化的 DistilBERT-base-uncased，並比較兩者在相同任務下的表現差異。

動態填充技術 (Dynamic Padding)：捨棄傳統的固定長度補齊，採用 DataCollatorWithPadding 實作動態填充，每個批次（Batch）僅填充至該組資料的最長長度，顯著降低了運算成本並提升訓練速度。

全方位評估指標：除了準確率 (Accuracy) 外，計算了加權精確率 (Precision)、召回率 (Recall) 與 F1-score，確保模型在各類別情緒上穩定的表現。

📊 實驗結果 (Test Set 評估)
在訓練期間，每個訓練週期 (Epochs) 後，兩款模型均展現了卓越的分類能力，其中 DistilBERT 以更精簡的架構取得了略優的成績：

技術觀察：實測發現，DistilBERT 在此情緒分類任務中不僅推論速度較快，其精確度亦能與完整版 BERT，是極佳的高效率方案
最後使用T4-GPU，會快非常多
