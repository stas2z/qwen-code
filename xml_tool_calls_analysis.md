# Анализ обработки XML-like Tool Calls в Qwen Code

## Обзор

Qwen Code поддерживает несколько форматов вызова инструментов (tool calls) в зависимости от модели:

1. **XML Format** - для моделей qwen*-coder (например, qwen3-coder, qwen2.5-coder)
2. **JSON Format** - для моделей qwen*-vl (например, qwen-vl, qwen3-vl)
3. **Bracket Format** - для остальных моделей (general)

