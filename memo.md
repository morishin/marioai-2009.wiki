# Memo
## src/python/competition/ipymario.py がやってること
- Agent と Task (MarioTask) を渡して Experiment (EpisodicExperiment) を生成
- Experiment は Task が終了判定されるまで _oneInteraction を繰り返し呼び出す
- _oneInteraction でやってること
   - Task の getObservation を呼びサーバからマリオの状態情報を取得 (パース処理は MarioEnvironment の getSensors)
   - マリオの状態情報を Agent の integrateObservation に渡し、 Agent は次のアクションを決定する
   - Agent の getAction で決定されたアクションを取り出し、Task の performAction に渡して実行する
   - Task の getReward で現在のスコアを取得し Agent の giveReward に渡して知らせる