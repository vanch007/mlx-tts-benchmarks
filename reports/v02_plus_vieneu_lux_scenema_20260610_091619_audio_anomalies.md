# mlx-tts-benchmark - 音频异常分类报告

- Run ID：`v02_plus_vieneu_lux_scenema_20260610_091619`
- 音频异常样本数：`1185`
- 性能提示样本数：`0`
- 说明：`slow_generation` 只表示生成慢，不计入音频听感/内容异常；`high_content_error` 需要结合试听和 ASR 复核。

## 模型汇总

| 模型 | 严重 | 高 | 中 | 低 | 分类计数 |
|---|---:|---:|---:|---:|---|
| `mlx_audio8_realistic_air_bf16` | 44 | 0 | 0 | 0 | 音频文件缺失=44 |
| `mlx_auk_base_bf16` | 22 | 0 | 0 | 0 | 音频文件缺失=22 |
| `mlx_breeze_tts2_8bit` | 23 | 0 | 0 | 0 | 音频文件缺失=23 |
| `mlx_caramel2_1_1b_bf16` | 0 | 0 | 1 | 0 | 内容错误偏高=1 |
| `mlx_confucius4_tts_int8` | 29 | 0 | 0 | 0 | 音频文件缺失=29 |
| `mlx_cosyvoice3_0_5b_fp16` | 35 | 0 | 0 | 0 | 音频文件缺失=35 |
| `mlx_dots_tts_full_int8_g64` | 48 | 0 | 0 | 0 | 音频文件缺失=48 |
| `mlx_drama3_4bit` | 32 | 0 | 0 | 0 | 音频文件缺失=32 |
| `mlx_drama3_ja_8bit` | 42 | 0 | 0 | 0 | 音频文件缺失=42 |
| `mlx_fireredaudio_8bit` | 22 | 0 | 0 | 0 | 音频文件缺失=22 |
| `mlx_fireredtts3_base_bf16` | 46 | 0 | 0 | 0 | 音频文件缺失=46 |
| `mlx_higgs_audio_v3_4b` | 75 | 0 | 0 | 0 | 音频文件缺失=75 |
| `mlx_indextts2_v25_8bit` | 32 | 0 | 0 | 0 | 音频文件缺失=32 |
| `mlx_indextts2_vietnamese_8bit` | 16 | 0 | 0 | 0 | 音频文件缺失=16 |
| `mlx_kitten_tts2_mini` | 22 | 0 | 0 | 0 | 音频文件缺失=22 |
| `mlx_kitten_tts2_nano` | 14 | 0 | 0 | 0 | 音频文件缺失=14 |
| `mlx_kitten_tts2_pico` | 14 | 0 | 0 | 0 | 音频文件缺失=14 |
| `mlx_kokoro_82m_bf16` | 20 | 0 | 0 | 0 | 音频文件缺失=20 |
| `mlx_magpie_tts_357m` | 24 | 0 | 0 | 0 | 音频文件缺失=24 |
| `mlx_ming3_0_5b_8bit` | 32 | 0 | 0 | 0 | 音频文件缺失=32 |
| `mlx_ming3_tiny_7_9b_8bit` | 32 | 0 | 0 | 0 | 音频文件缺失=32 |
| `mlx_moss_tts_local_transformer_v1_5` | 55 | 0 | 0 | 0 | 音频文件缺失=55 |
| `mlx_moss_tts_v15_8b_8bit` | 52 | 0 | 0 | 0 | 音频文件缺失=52 |
| `mlx_omnivoice_8bit_trim60` | 71 | 0 | 0 | 0 | 音频文件缺失=71 |
| `mlx_omnivoice_vietnamese_8bit` | 71 | 0 | 0 | 0 | 音频文件缺失=71 |
| `mlx_pocket_tts_v4` | 18 | 0 | 0 | 0 | 音频文件缺失=18 |
| `mlx_qwen3_tts_custom_voice_official_int8` | 7 | 0 | 0 | 0 | 音频文件缺失=7 |
| `mlx_qwen3_tts_official_int8` | 28 | 0 | 0 | 0 | 音频文件缺失=28 |
| `mlx_qwen3_tts_voice_design_official_int8` | 9 | 0 | 0 | 0 | 音频文件缺失=9 |
| `mlx_reverb_tts_bf16` | 18 | 0 | 0 | 0 | 音频文件缺失=18 |
| `mlx_supertonic3_mlx` | 38 | 0 | 0 | 0 | 音频文件缺失=38 |
| `mlx_vieneu_v3_turbo` | 13 | 0 | 0 | 0 | 音频文件缺失=13 |
| `mlx_voxcpm2_bf16_dit` | 64 | 0 | 0 | 0 | 音频文件缺失=64 |
| `mlx_voxmel_0_3b_8bit` | 20 | 0 | 0 | 0 | 音频文件缺失=20 |
| `mlx_voxmel_0_6b_8bit` | 20 | 0 | 0 | 0 | 音频文件缺失=20 |
| `mlx_zonos3_mini_ptq` | 60 | 0 | 0 | 0 | 音频文件缺失=60 |
| `mlx_zonos3_small_nvfp4` | 0 | 5 | 11 | 0 | 疑似底噪/杂音=4；大段静音=3；内容错误偏高=3；内容严重错误=2；音量过低=2；语速异常=2 |

## mlx_audio8_realistic_air_bf16

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml id reading (`ml_id_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_id_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ms reading (`ml_ms_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_ms_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml no reading (`ml_no_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_no_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sv reading (`ml_sv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_sv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/audio8air_20261118/mlx_audio8_realistic_air_bf16/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_auk_base_bf16

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文近讲 ASMR 女声音色设计 (`control_voice_design_asmr`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/control_voice_design_asmr.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文儿童故事女声音色设计 (`control_voice_design_child`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/control_voice_design_child.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/auk_20261127/mlx_auk_base_bf16/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_breeze_tts2_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文笑声副语言控制 (`control_token_laugh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/control_token_laugh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文近讲 ASMR 女声音色设计 (`control_voice_design_asmr`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/control_voice_design_asmr.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文儿童故事女声音色设计 (`control_voice_design_child`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/control_voice_design_child.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_breeze_tts2_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_breeze_tts2_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_breeze_tts2_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_breeze_tts2_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_breeze_tts2_8bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_breeze_tts2_8bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_breeze_tts2_8bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_breeze_tts2_8bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_breeze_tts2_8bit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_caramel2_1_1b_bf16

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| medium | 内容错误偏高 | 英文数字、时间与价格朗读 (`core_en_numbers`) | CER=0.1509，WER=0.4。 | 复核 ASR 转写与音频；若音频确实错读，调整 prompt、语言参数或模型筛选。 |

## mlx_confucius4_tts_int8

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文疑惑情绪参考迁移 (`control_emotion_prompt_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_confucius4_20261117/mlx_confucius4_tts_int8/control_emotion_prompt_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文播客节奏参考迁移 (`control_style_transfer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_confucius4_20261117/mlx_confucius4_tts_int8/control_style_transfer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文耳语参考风格迁移 (`control_whisper_style`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_confucius4_20261117/mlx_confucius4_tts_int8/control_whisper_style.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ja2_20261117/mlx_confucius4_tts_int8/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ja2_20261117/mlx_confucius4_tts_int8/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_confucius4_tts_int8/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_cosyvoice3_0_5b_fp16

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_cosyvoice3_20261117/mlx_cosyvoice3_0_5b_fp16/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_cosyvoice3_20261117/mlx_cosyvoice3_0_5b_fp16/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_cosyvoice3_20261117/mlx_cosyvoice3_0_5b_fp16/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_cosyvoice3_20261117/mlx_cosyvoice3_0_5b_fp16/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文开心情绪标签控制 (`control_emotion_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_cosyvoice3_20261117/mlx_cosyvoice3_0_5b_fp16/control_emotion_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文悲伤情绪标签控制 (`control_emotion_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_cosyvoice3_20261117/mlx_cosyvoice3_0_5b_fp16/control_emotion_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ja2_20261117/mlx_cosyvoice3_0_5b_fp16/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ja2_20261117/mlx_cosyvoice3_0_5b_fp16/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/newmodels2_20261117/mlx_cosyvoice3_0_5b_fp16/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_dots_tts_full_int8_g64

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文疑惑情绪参考迁移 (`control_emotion_prompt_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/control_emotion_prompt_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文播客节奏参考迁移 (`control_style_transfer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/control_style_transfer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文耳语参考风格迁移 (`control_whisper_style`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/control_whisper_style.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_dots_tts_full_int8_g64/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_dots_tts_full_int8_g64/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_dots_tts_full_int8_g64/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_dots_tts_full_int8_g64/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_dots_tts_full_int8_g64/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_dots_tts_full_int8_g64/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_dots_tts_full_int8_g64/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_dots_tts_full_int8_g64/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml cs reading (`ml_cs_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_cs_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml el reading (`ml_el_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_el_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml id reading (`ml_id_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_id_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ro reading (`ml_ro_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_ro_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml uk reading (`ml_uk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_dots_tts_full_int8_g64/ml_uk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_dots_tts_full_int8_g64/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_drama3_4bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/protocol_repair_20261016/mlx_drama3_4bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/protocol_repair_20261016/mlx_drama3_4bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_drama3_20261117/mlx_drama3_4bit/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_drama3_20261117/mlx_drama3_4bit/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文笑声副语言控制 (`control_token_laugh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/control_token_laugh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文耳语参考风格迁移 (`control_whisper_style`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_drama3_20261117/mlx_drama3_4bit/control_whisper_style.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_e_drama3_20261116/mlx_drama3_4bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_e_drama3_20261116/mlx_drama3_4bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_e_drama3_20261116/mlx_drama3_4bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_e_drama3_20261116/mlx_drama3_4bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_e_drama3_20261116/mlx_drama3_4bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_e_drama3_20261116/mlx_drama3_4bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_e_drama3_20261116/mlx_drama3_4bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_e_drama3_20261116/mlx_drama3_4bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_drama3_4bit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_drama3_ja_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文开心情绪标签控制 (`control_emotion_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_emotion_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文悲伤情绪标签控制 (`control_emotion_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_emotion_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文笑声副语言控制 (`control_token_laugh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_token_laugh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文近讲 ASMR 女声音色设计 (`control_voice_design_asmr`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_voice_design_asmr.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文儿童故事女声音色设计 (`control_voice_design_child`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_voice_design_child.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语体育解说角色音色设计 (`control_voice_design_sports`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_voice_design_sports.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文耳语参考风格迁移 (`control_whisper_style`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/control_whisper_style.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/drama3ja_20261126/mlx_drama3_ja_8bit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_fireredaudio_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文近讲 ASMR 女声音色设计 (`control_voice_design_asmr`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/control_voice_design_asmr.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文儿童故事女声音色设计 (`control_voice_design_child`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/control_voice_design_child.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_c_20261116/mlx_fireredaudio_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_c_20261116/mlx_fireredaudio_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_c_20261116/mlx_fireredaudio_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_c_20261116/mlx_fireredaudio_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_c_20261116/mlx_fireredaudio_8bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_c_20261116/mlx_fireredaudio_8bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_c_20261116/mlx_fireredaudio_8bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_c_20261116/mlx_fireredaudio_8bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_fireredaudio_8bit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_fireredtts3_base_bf16

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 四川话日常沟通方言能力 (`core_sichuan_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_sichuan_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml cs reading (`ml_cs_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_cs_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml el reading (`ml_el_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_el_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml id reading (`ml_id_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_id_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ro reading (`ml_ro_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_ro_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml uk reading (`ml_uk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/ml_uk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/firered3_20261118/mlx_fireredtts3_base_bf16/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_higgs_audio_v3_4b

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_higgs_20261117/mlx_higgs_audio_v3_4b/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_higgs_20261117/mlx_higgs_audio_v3_4b/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_higgs_20261117/mlx_higgs_audio_v3_4b/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文开心情绪标签控制 (`control_emotion_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/control_emotion_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文疑惑情绪参考迁移 (`control_emotion_prompt_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/control_emotion_prompt_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文悲伤情绪标签控制 (`control_emotion_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/control_emotion_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文播客节奏参考迁移 (`control_style_transfer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/control_style_transfer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文笑声副语言控制 (`control_token_laugh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/control_token_laugh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文耳语参考风格迁移 (`control_whisper_style`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/control_whisper_style.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_higgs_audio_v3_4b/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_higgs_audio_v3_4b/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_higgs_audio_v3_4b/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/v02_plus_vieneu_lux_scenema_20260610_091619__core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_higgs_audio_v3_4b/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_higgs_audio_v3_4b/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_higgs_audio_v3_4b/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/v02_plus_vieneu_lux_scenema_20260610_091619__core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/v02_plus_vieneu_lux_scenema_20260610_091619__core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_higgs_audio_v3_4b/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_higgs_audio_v3_4b/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml bg reading (`ml_bg_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_bg_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml cs reading (`ml_cs_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_cs_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml da reading (`ml_da_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_da_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml el reading (`ml_el_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_el_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml et reading (`ml_et_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_et_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fa reading (`ml_fa_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_higgs_capfix_20261116/mlx_higgs_audio_v3_4b/ml_fa_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_higgs_capfix_20261116/mlx_higgs_audio_v3_4b/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fil reading (`ml_fil_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_fil_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml he reading (`ml_he_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_higgs_capfix_20261116/mlx_higgs_audio_v3_4b/ml_he_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hr reading (`ml_hr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_hr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hu reading (`ml_hu_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_hu_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml id reading (`ml_id_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_20261115/mlx_higgs_audio_v3_4b/ml_id_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_20261115/mlx_higgs_audio_v3_4b/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml lt reading (`ml_lt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_lt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml lv reading (`ml_lv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_lv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml mk reading (`ml_mk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_mk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ms reading (`ml_ms_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_higgs_capfix_20261116/mlx_higgs_audio_v3_4b/ml_ms_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml no reading (`ml_no_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_no_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_higgs_capfix_20261116/mlx_higgs_audio_v3_4b/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_20261115/mlx_higgs_audio_v3_4b/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ro reading (`ml_ro_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_ro_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_20261115/mlx_higgs_audio_v3_4b/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sk reading (`ml_sk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_sk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sl reading (`ml_sl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_sl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sv reading (`ml_sv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_sv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sw reading (`ml_sw_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_higgs_capfix_20261116/mlx_higgs_audio_v3_4b/ml_sw_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ta reading (`ml_ta_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_higgs_capfix_20261116/mlx_higgs_audio_v3_4b/ml_ta_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml te reading (`ml_te_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_higgs_capfix_20261116/mlx_higgs_audio_v3_4b/ml_te_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_higgs_capfix_20261116/mlx_higgs_audio_v3_4b/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_higgs_capfix_20261116/mlx_higgs_audio_v3_4b/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml uk reading (`ml_uk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext5_higgs_20261116/mlx_higgs_audio_v3_4b/ml_uk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文流行歌曲风格生成 (`voxcpm2_song_en_pop`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/voxcpm2_song_en_pop.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文女声歌曲风格生成 (`voxcpm2_song_zh_female`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/voxcpm2_song_zh_female.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_higgs_audio_v3_4b/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_indextts2_v25_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_indextts_20261117/mlx_indextts2_v25_8bit/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_indextts_20261117/mlx_indextts2_v25_8bit/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_indextts_20261117/mlx_indextts2_v25_8bit/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文开心情绪标签控制 (`control_emotion_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/control_emotion_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文疑惑情绪参考迁移 (`control_emotion_prompt_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_indexemo_20261118/mlx_indextts2_v25_8bit/control_emotion_prompt_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文悲伤情绪标签控制 (`control_emotion_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/control_emotion_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_indextts2_v25_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_indextts2_v25_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_indextts2_v25_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_indextts2_v25_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_indextts2_v25_8bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_indextts2_v25_8bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_indextts2_v25_8bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_indextts2_v25_8bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_indextts2_v25_8bit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_indextts2_vietnamese_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_vi_20261117/mlx_indextts2_vietnamese_8bit/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_vi_20261117/mlx_indextts2_vietnamese_8bit/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_vi_20261117/mlx_indextts2_vietnamese_8bit/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/vi_full_20261117/mlx_indextts2_vietnamese_8bit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_kitten_tts2_mini

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml da reading (`ml_da_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/ml_da_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sv reading (`ml_sv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/ml_sv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sw reading (`ml_sw_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/ml_sw_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_mini/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_kitten_tts2_nano

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_nano/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_kitten_tts2_pico

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kitten2_20261118/mlx_kitten_tts2_pico/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_kokoro_82m_bf16

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/kokoro_20261127/mlx_kokoro_82m_bf16/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |

## mlx_magpie_tts_357m

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_magpie_tts_357m/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |

## mlx_ming3_0_5b_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_05b_frontpad_t1_20261126/mlx_ming3_0_5b_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_05b_frontpad_t1_20261126/mlx_ming3_0_5b_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_05b_frontpad_t1_20261126/mlx_ming3_0_5b_8bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_ming3_20261117/mlx_ming3_0_5b_8bit/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_ming3_20261117/mlx_ming3_0_5b_8bit/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_ming3_20261117/mlx_ming3_0_5b_8bit/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文开心情绪标签控制 (`control_emotion_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/control_emotion_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文悲伤情绪标签控制 (`control_emotion_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/control_emotion_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文笑声副语言控制 (`control_token_laugh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_ming3_20261117/mlx_ming3_0_5b_8bit/control_token_laugh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文近讲 ASMR 女声音色设计 (`control_voice_design_asmr`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/control_voice_design_asmr.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文儿童故事女声音色设计 (`control_voice_design_child`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/control_voice_design_child.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_ming3_0_5b_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_ming3_0_5b_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_ming3_0_5b_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_ming3_0_5b_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 四川话日常沟通方言能力 (`core_sichuan_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/core_sichuan_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_ming3_0_5b_8bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_ming3_0_5b_8bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_ming3_0_5b_8bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_ming3_0_5b_8bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_05b_frontpad_t1_20261126/mlx_ming3_0_5b_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/20261021_231227/mlx_ming3_0_5b_8bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |

## mlx_ming3_tiny_7_9b_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文开心情绪标签控制 (`control_emotion_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/control_emotion_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文悲伤情绪标签控制 (`control_emotion_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/control_emotion_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文笑声副语言控制 (`control_token_laugh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/control_token_laugh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文近讲 ASMR 女声音色设计 (`control_voice_design_asmr`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/control_voice_design_asmr.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文儿童故事女声音色设计 (`control_voice_design_child`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/control_voice_design_child.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 四川话日常沟通方言能力 (`core_sichuan_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_sichuan_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ming3_tiny_moefast_t1_20261126/mlx_ming3_tiny_7_9b_8bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |

## mlx_moss_tts_local_transformer_v1_5

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文十秒目标时长控制 (`control_duration_10s`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/control_duration_10s.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文二十秒目标时长控制 (`control_duration_20s`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/control_duration_20s.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文三秒目标时长控制 (`control_duration_3s`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/control_duration_3s.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_moss_tts_local_transformer_v1_5/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_moss_tts_local_transformer_v1_5/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_moss_tts_local_transformer_v1_5/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/v02_plus_vieneu_lux_scenema_20260610_091619__core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_moss_tts_local_transformer_v1_5/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_moss_tts_local_transformer_v1_5/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_moss_tts_local_transformer_v1_5/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/moss_tokfix_20261117/mlx_moss_tts_local_transformer_v1_5/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/v02_plus_vieneu_lux_scenema_20260610_091619__core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_moss_tts_local_transformer_v1_5/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_moss_tts_local_transformer_v1_5/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml cs reading (`ml_cs_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_cs_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml da reading (`ml_da_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_da_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml el reading (`ml_el_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_moss_capfix_20261116/mlx_moss_tts_local_transformer_v1_5/ml_el_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fa reading (`ml_fa_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_fa_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_moss_capfix_20261116/mlx_moss_tts_local_transformer_v1_5/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml he reading (`ml_he_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext6_moss_capfix_20261116/mlx_moss_tts_local_transformer_v1_5/ml_he_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hu reading (`ml_hu_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_hu_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml mk reading (`ml_mk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_mk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ms reading (`ml_ms_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_ms_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ro reading (`ml_ro_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_ro_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sv reading (`ml_sv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_sv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sw reading (`ml_sw_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_sw_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/moss_tokfix_20261117/mlx_moss_tts_local_transformer_v1_5/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_moss_tts_local_transformer_v1_5/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | MOSS 中文显式停顿标记 (`moss_pause_markup_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/moss_pause_markup_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_moss_tts_local_transformer_v1_5/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_moss_tts_v15_8b_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml cs reading (`ml_cs_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_cs_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml da reading (`ml_da_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_da_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml el reading (`ml_el_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_el_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fa reading (`ml_fa_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_fa_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fil reading (`ml_fil_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_fil_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml he reading (`ml_he_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_he_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hu reading (`ml_hu_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_hu_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml mk reading (`ml_mk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_mk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ms reading (`ml_ms_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_ms_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ro reading (`ml_ro_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_ro_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sv reading (`ml_sv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_sv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sw reading (`ml_sw_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_sw_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_moss_tts_v15_8b_8bit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_omnivoice_8bit_trim60

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文十秒目标时长控制 (`control_duration_10s`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/control_duration_10s.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文二十秒目标时长控制 (`control_duration_20s`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/control_duration_20s.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文三秒目标时长控制 (`control_duration_3s`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/control_duration_3s.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文笑声副语言控制 (`control_token_laugh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/control_token_laugh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文近讲 ASMR 女声音色设计 (`control_voice_design_asmr`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/control_voice_design_asmr.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文儿童故事女声音色设计 (`control_voice_design_child`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/control_voice_design_child.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 四川话日常沟通方言能力 (`core_sichuan_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_sichuan_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml bg reading (`ml_bg_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_bg_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml cs reading (`ml_cs_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_cs_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml da reading (`ml_da_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_da_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml el reading (`ml_el_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_el_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml et reading (`ml_et_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_et_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fa reading (`ml_fa_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_fa_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fil reading (`ml_fil_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_fil_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml he reading (`ml_he_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_he_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hr reading (`ml_hr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_hr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hu reading (`ml_hu_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_hu_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml id reading (`ml_id_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_id_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml lt reading (`ml_lt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_lt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml lv reading (`ml_lv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_lv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml mk reading (`ml_mk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_mk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ms reading (`ml_ms_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_ms_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml no reading (`ml_no_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_no_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ro reading (`ml_ro_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_ro_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sk reading (`ml_sk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_sk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sl reading (`ml_sl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_sl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sv reading (`ml_sv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_sv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sw reading (`ml_sw_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_sw_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ta reading (`ml_ta_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_ta_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml te reading (`ml_te_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_te_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml uk reading (`ml_uk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/ml_uk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_8bit_trim60/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_omnivoice_vietnamese_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文十秒目标时长控制 (`control_duration_10s`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/control_duration_10s.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文二十秒目标时长控制 (`control_duration_20s`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/control_duration_20s.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文三秒目标时长控制 (`control_duration_3s`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/control_duration_3s.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文笑声副语言控制 (`control_token_laugh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/control_token_laugh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文近讲 ASMR 女声音色设计 (`control_voice_design_asmr`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/control_voice_design_asmr.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文儿童故事女声音色设计 (`control_voice_design_child`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/control_voice_design_child.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 四川话日常沟通方言能力 (`core_sichuan_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_sichuan_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml bg reading (`ml_bg_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_bg_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml cs reading (`ml_cs_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_cs_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml da reading (`ml_da_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_da_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml el reading (`ml_el_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_el_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml et reading (`ml_et_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_et_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fa reading (`ml_fa_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_fa_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fil reading (`ml_fil_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_fil_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml he reading (`ml_he_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_he_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hr reading (`ml_hr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_hr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hu reading (`ml_hu_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_hu_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml id reading (`ml_id_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_id_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml lt reading (`ml_lt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_lt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml lv reading (`ml_lv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_lv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml mk reading (`ml_mk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_mk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ms reading (`ml_ms_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_ms_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml no reading (`ml_no_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_no_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ro reading (`ml_ro_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_ro_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sk reading (`ml_sk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_sk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sl reading (`ml_sl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_sl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sv reading (`ml_sv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_sv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sw reading (`ml_sw_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_sw_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ta reading (`ml_ta_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_ta_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml te reading (`ml_te_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_te_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml uk reading (`ml_uk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/ml_uk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/omni_t5_20261203/mlx_omnivoice_vietnamese_8bit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_pocket_tts_v4

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/pocketv4_24l_20261118/mlx_pocket_tts_v4/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_qwen3_tts_custom_voice_official_int8

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_custom_voice_official_int8/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_qwenvar_20261119/mlx_qwen3_tts_custom_voice_official_int8/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_qwenvar_20261119/mlx_qwen3_tts_custom_voice_official_int8/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_qwenvar_20261119/mlx_qwen3_tts_custom_voice_official_int8/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文开心情绪标签控制 (`control_emotion_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_custom_voice_official_int8/control_emotion_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文悲伤情绪标签控制 (`control_emotion_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_custom_voice_official_int8/control_emotion_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 四川话日常沟通方言能力 (`core_sichuan_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_custom_voice_official_int8/core_sichuan_dialect.wav | 重跑该样本并检查输出路径映射。 |

## mlx_qwen3_tts_official_int8

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_b_20261116/mlx_qwen3_tts_official_int8/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_b_20261116/mlx_qwen3_tts_official_int8/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_b_20261116/mlx_qwen3_tts_official_int8/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/v02_plus_vieneu_lux_scenema_20260610_091619__core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_b_20261116/mlx_qwen3_tts_official_int8/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 四川话日常沟通方言能力 (`core_sichuan_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/core_sichuan_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_b_20261116/mlx_qwen3_tts_official_int8/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_b_20261116/mlx_qwen3_tts_official_int8/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/v02_plus_vieneu_lux_scenema_20260610_091619__core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/v02_plus_vieneu_lux_scenema_20260610_091619__core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_b_20261116/mlx_qwen3_tts_official_int8/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_b_20261116/mlx_qwen3_tts_official_int8/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_qwen3_tts_official_int8/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_qwen3_tts_official_int8/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext3_20261116/mlx_qwen3_tts_official_int8/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_official_int8/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |

## mlx_qwen3_tts_voice_design_official_int8

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_voice_design_official_int8/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_qwenvar_20261119/mlx_qwen3_tts_voice_design_official_int8/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_qwenvar_20261119/mlx_qwen3_tts_voice_design_official_int8/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_qwenvar_20261119/mlx_qwen3_tts_voice_design_official_int8/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文开心情绪标签控制 (`control_emotion_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_voice_design_official_int8/control_emotion_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文悲伤情绪标签控制 (`control_emotion_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_voice_design_official_int8/control_emotion_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文近讲 ASMR 女声音色设计 (`control_voice_design_asmr`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_voice_design_official_int8/control_voice_design_asmr.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文儿童故事女声音色设计 (`control_voice_design_child`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_voice_design_official_int8/control_voice_design_child.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语体育解说角色音色设计 (`control_voice_design_sports`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_qwen3_tts_voice_design_official_int8/control_voice_design_sports.wav | 重跑该样本并检查输出路径映射。 |

## mlx_reverb_tts_bf16

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/reverb_20261127/mlx_reverb_tts_bf16/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_supertonic3_mlx

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 英文笑声副语言控制 (`control_token_laugh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_supertonic_20261117/mlx_supertonic3_mlx/control_token_laugh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_supertonic3_mlx/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_supertonic3_mlx/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_supertonic3_mlx/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_supertonic3_mlx/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml bg reading (`ml_bg_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_bg_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml cs reading (`ml_cs_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_cs_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml da reading (`ml_da_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_da_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml el reading (`ml_el_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_el_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml et reading (`ml_et_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_et_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hr reading (`ml_hr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_hr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hu reading (`ml_hu_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_hu_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml id reading (`ml_id_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_id_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml lt reading (`ml_lt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_lt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml lv reading (`ml_lv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_lv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ro reading (`ml_ro_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_ro_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sk reading (`ml_sk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_sk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sl reading (`ml_sl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_sl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sv reading (`ml_sv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_sv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml uk reading (`ml_uk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext2_20261116/mlx_supertonic3_mlx/ml_uk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_supertonic3_mlx/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_vieneu_v3_turbo

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/tier2_20261128/mlx_vieneu_v3_turbo/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_voxcpm2_bf16_dit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_voxcpm2_20261117/mlx_voxcpm2_bf16_dit/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_voxcpm2_20261117/mlx_voxcpm2_bf16_dit/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/gap_voxcpm2_20261117/mlx_voxcpm2_bf16_dit/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文开心情绪标签控制 (`control_emotion_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/control_emotion_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文疑惑情绪参考迁移 (`control_emotion_prompt_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/control_emotion_prompt_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文悲伤情绪标签控制 (`control_emotion_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/control_emotion_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文播客节奏参考迁移 (`control_style_transfer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/control_style_transfer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文近讲 ASMR 女声音色设计 (`control_voice_design_asmr`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/control_voice_design_asmr.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文儿童故事女声音色设计 (`control_voice_design_child`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/control_voice_design_child.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语体育解说角色音色设计 (`control_voice_design_sports`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/control_voice_design_sports.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文耳语参考风格迁移 (`control_whisper_style`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/control_whisper_style.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxcpm2_bf16_dit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxcpm2_bf16_dit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxcpm2_bf16_dit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxcpm2_bf16_dit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 四川话日常沟通方言能力 (`core_sichuan_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_sichuan_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 粤语科普播客方言能力 (`core_yue_dialect`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_yue_dialect.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxcpm2_bf16_dit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxcpm2_bf16_dit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxcpm2_bf16_dit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxcpm2_bf16_dit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml da reading (`ml_da_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_da_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml el reading (`ml_el_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_el_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fil reading (`ml_fil_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_fil_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml he reading (`ml_he_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_he_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml id reading (`ml_id_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_id_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ms reading (`ml_ms_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_ms_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml no reading (`ml_no_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_no_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sv reading (`ml_sv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_sv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sw reading (`ml_sw_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_sw_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/ml_ext_vox_20261115/mlx_voxcpm2_bf16_dit/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文流行歌曲风格生成 (`voxcpm2_song_en_pop`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/voxcpm2_song_en_pop.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文女声歌曲风格生成 (`voxcpm2_song_zh_female`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/voxcpm2_song_zh_female.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxcpm2_bf16_dit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_voxmel_0_3b_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/voxmel03b_20261118/mlx_voxmel_0_3b_8bit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_voxmel_0_6b_8bit

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxmel_0_6b_8bit/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxmel_0_6b_8bit/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxmel_0_6b_8bit/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxmel_0_6b_8bit/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxmel_0_6b_8bit/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxmel_0_6b_8bit/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxmel_0_6b_8bit/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/content_ext_20261116/mlx_voxmel_0_6b_8bit/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/v02_plus_vieneu_lux_scenema_20260610_091619/mlx_voxmel_0_6b_8bit/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_zonos3_mini_ptq

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| critical | 音频文件缺失 | 三秒英文短参考音色克隆 (`clone_3s_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_ref_20261118/mlx_zonos3_mini_ptq/clone_3s_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色克隆 (`clone_en_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_ref_20261118/mlx_zonos3_mini_ptq/clone_en_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语参考音色克隆 (`clone_vi_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_ref_20261118/mlx_zonos3_mini_ptq/clone_vi_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色克隆 (`clone_zh_same`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_ref_20261118/mlx_zonos3_mini_ptq/clone_zh_same.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文愤怒情绪标签控制 (`control_emotion_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/control_emotion_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：愤怒 (`control_emotion_en_angry`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/control_emotion_en_angry.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：开心 (`control_emotion_en_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/control_emotion_en_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/control_emotion_en_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文开心情绪标签控制 (`control_emotion_happy`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/control_emotion_happy.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文悲伤情绪标签控制 (`control_emotion_sad`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/control_emotion_sad.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_ar_names.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 德语清晰友好指令朗读 (`core_de_instruction`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_de_instruction.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文缩写词朗读 (`core_en_acronyms`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_en_acronyms.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文日期、时间与单位朗读 (`core_en_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_en_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文同形异音词朗读 (`core_en_homographs`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_en_homographs.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文数字、时间与价格朗读 (`core_en_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_en_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文普通长句朗读 (`core_en_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_en_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 西语疑问句语调与停顿 (`core_es_question`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_es_question.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 法语长句呼吸与音色稳定 (`core_fr_long_sentence`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_fr_long_sentence.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 印地语金额、日期和姓名朗读 (`core_hi_amount`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_hi_amount.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 日语汇率新闻朗读 (`core_ja_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_ja_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 韩语客服确认话术朗读 (`core_ko_customer`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_ko_customer.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 越南语无参考文本朗读 (`core_vi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_vi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文地址与人名朗读 (`core_zh_address`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_zh_address.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文日期、时间与单位朗读 (`core_zh_date_units`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_zh_date_units.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中英混读品牌与订单号朗读 (`core_zh_en_codeswitch`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_zh_en_codeswitch.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文数字、时间与订单号朗读 (`core_zh_numbers`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_zh_numbers.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文普通长句朗读 (`core_zh_plain_long`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_zh_plain_long.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文多音字朗读 (`core_zh_polyphone`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/core_zh_polyphone.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml bg reading (`ml_bg_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_bg_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml cs reading (`ml_cs_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_cs_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml da reading (`ml_da_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_da_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml el reading (`ml_el_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_el_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml fi reading (`ml_fi_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_fi_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml he reading (`ml_he_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_he_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml hu reading (`ml_hu_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_hu_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml id reading (`ml_id_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_id_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml it reading (`ml_it_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_it_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ms reading (`ml_ms_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_ms_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml nl reading (`ml_nl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_nl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml no reading (`ml_no_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_no_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pl reading (`ml_pl_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_pl_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml pt reading (`ml_pt_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_pt_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ro reading (`ml_ro_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_ro_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ru reading (`ml_ru_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_ru_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sk reading (`ml_sk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_sk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml sv reading (`ml_sv_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_sv_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml ta reading (`ml_ta_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_ta_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml te reading (`ml_te_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_te_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml th reading (`ml_th_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_th_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml tr reading (`ml_tr_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_tr_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | ml uk reading (`ml_uk_reading`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/ml_uk_reading.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文表演式参考音色克隆 (`scenema_clone_tarkin_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_ref_20261118/mlx_zonos3_mini_ptq/scenema_clone_tarkin_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本角色连续性 (`scenema_longform_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/scenema_longform_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说西语克隆 (`scenema_polyglot_obama_es`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_ref_20261118/mlx_zonos3_mini_ptq/scenema_polyglot_obama_es.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文长文本连续稳定性 (`stress_long_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/stress_long_en.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文长文本连续稳定性 (`stress_long_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_20261118/mlx_zonos3_mini_ptq/stress_long_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_ref_20261118/mlx_zonos3_mini_ptq/xling_en_to_ja.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_ref_20261118/mlx_zonos3_mini_ptq/xling_en_to_zh.wav | 重跑该样本并检查输出路径映射。 |
| critical | 音频文件缺失 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | 文件不存在：/Users/vanch/tts-test-project/results/generated/zonos3_ref_20261118/mlx_zonos3_mini_ptq/xling_zh_to_en.wav | 重跑该样本并检查输出路径映射。 |

## mlx_zonos3_small_nvfp4

| 严重度 | 分类 | 测试项 | 诊断 | 建议 |
|---|---|---|---|---|
| high | 内容严重错误 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | CER=0.9714，内容几乎不可对齐。 | 优先人工试听；若确认异常，修正语言/提示词/参考文本或从该模型能力边界移除。 |
| high | 内容严重错误 | 中文参考音色说英文克隆 (`xling_zh_to_en`) | CER=1.0，内容几乎不可对齐。 | 优先人工试听；若确认异常，修正语言/提示词/参考文本或从该模型能力边界移除。 |
| high | 大段静音 | 日语汇率新闻朗读 (`core_ja_reading`) | 静音占比 0.787，RMS=-49.95 dBFS。 | 检查前后静音裁剪、vocoder 输出和参考音频预处理。 |
| high | 大段静音 | ml sw reading (`ml_sw_reading`) | 静音占比 0.951，RMS=-57.883 dBFS。 | 检查前后静音裁剪、vocoder 输出和参考音频预处理。 |
| high | 大段静音 | ml te reading (`ml_te_reading`) | 静音占比 0.913，RMS=-55.506 dBFS。 | 检查前后静音裁剪、vocoder 输出和参考音频预处理。 |
| medium | 内容错误偏高 | ml te reading (`ml_te_reading`) | CER=0.1618，WER=0.7273。 | 复核 ASR 转写与音频；若音频确实错读，调整 prompt、语言参数或模型筛选。 |
| medium | 内容错误偏高 | ml th reading (`ml_th_reading`) | CER=0.0，WER=1.0。 | 复核 ASR 转写与音频；若音频确实错读，调整 prompt、语言参数或模型筛选。 |
| medium | 内容错误偏高 | 英文参考音色说中文克隆 (`xling_en_to_zh`) | CER=0.55，WER=0.55。 | 复核 ASR 转写与音频；若音频确实错读，调整 prompt、语言参数或模型筛选。 |
| medium | 音量过低 | 英文情绪控制：悲伤 (`control_emotion_en_sad`) | RMS=-37.878 dBFS，整体音量偏低。 | 在适配器后处理阶段做峰值/RMS 归一化，避免过低音量影响听测和 ASR。 |
| medium | 音量过低 | 阿拉伯语城市名与数字朗读 (`core_ar_names`) | RMS=-42.989 dBFS，整体音量偏低。 | 在适配器后处理阶段做峰值/RMS 归一化，避免过低音量影响听测和 ASR。 |
| medium | 语速异常 | ml th reading (`ml_th_reading`) | 语速偏慢，约 0.2564 token/s，语速分 0.0。 | 复核音频是否过快/过慢；若确认，调整 speed/length/max-token 参数或把该样本标为模型语速控制缺陷。 |
| medium | 语速异常 | 英文参考音色说日语克隆 (`xling_en_to_ja`) | 语速偏快，约 22.8266 token/s，语速分 0.0。 | 复核音频是否过快/过慢；若确认，调整 speed/length/max-token 参数或把该样本标为模型语速控制缺陷。 |
| medium | 疑似底噪/杂音 | 西语体育解说角色音色设计 (`control_voice_design_sports`) | 噪声底约 -30.825 dBFS，语音/底噪差约 17.059 dB。 | 优先试听确认是否有持续底噪、嗡声或电流声；若确认，检查 vocoder、参考音频清洗和后处理增益。 |
| medium | 疑似底噪/杂音 | ml hr reading (`ml_hr_reading`) | 噪声底约 -21.428 dBFS，语音/底噪差约 13.1 dB。 | 优先试听确认是否有持续底噪、嗡声或电流声；若确认，检查 vocoder、参考音频清洗和后处理增益。 |
| medium | 疑似底噪/杂音 | 英文流行歌曲风格生成 (`voxcpm2_song_en_pop`) | 噪声底约 -23.13 dBFS，语音/底噪差约 8.578 dB。 | 优先试听确认是否有持续底噪、嗡声或电流声；若确认，检查 vocoder、参考音频清洗和后处理增益。 |
| medium | 疑似底噪/杂音 | 中文女声歌曲风格生成 (`voxcpm2_song_zh_female`) | 噪声底约 -29.357 dBFS，语音/底噪差约 16.181 dB。 | 优先试听确认是否有持续底噪、嗡声或电流声；若确认，检查 vocoder、参考音频清洗和后处理增益。 |
