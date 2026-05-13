# Prompt Log

## Prompt 1

How should I properly evaluate a time-series forecasting model without leakage?

## Prompt 2

What is a strong naive baseline for quarterly retail revenue forecasting?

## Prompt 3

How do I implement rolling or expanding window forecasting in Python?

## Prompt 4

What are common mistakes in time-series regression evaluation?

## Prompt 5

How should I explain look-ahead bias in a forecasting memo?

---

# Reflection

The LLM was useful for structuring the forecasting workflow and identifying potential sources of leakage. However, I had to correct several suggestions involving random train-test splits, which would have violated time-series ordering assumptions.

I also independently verified feature alignment, lag construction, and out-of-sample evaluation logic to ensure the model only used information available at prediction time.

The assistant was most useful for accelerating implementation and helping structure the written communication clearly.