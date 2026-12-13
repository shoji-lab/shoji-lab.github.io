---
layout: post
title: "【発表】NTCIR-19で莊司研究室のチーム「Shizud-AI」が発表しました"
categories: 発表
title_en: "[Presentation] The Shoji Lab team Shizud-AI presented its research at NTCIR-19"
---

こんにちは。最近、締切に追われて外食が増えているM2の金田です。

2026年12月8日から10日にかけて、東京都の国立情報学研究所（NII）で開かれた **NTCIR-19** の成果報告会に、莊司研究室のチーム「Shizud-AI」として参加しました。

メンバーは、M2の金田と大江優真君、M1の杉田大知君、莊司慶行先生の4人です。会場では金田がチームを代表して、口頭発表とポスター発表を行いました。

![ModelRetrievalセッションで口頭発表する金田](/assets/img/posts/20261210/presentation.webp)

## NTCIRとは？

NTCIR（NII Testbeds and Community for Information Access Research）は、情報検索や質問応答、要約、テキストマイニングなどの情報アクセス技術を、共通のデータセットと評価方法を用いて検証する国際的な研究プロジェクトです。

参加チームは、分野ごとに設定された「タスク」に取り組み、同じ課題に対するさまざまなアプローチを比較します。成果は報告会で共有され、公開された論文やデータセットは次の研究にも活用されます。

会場の案内によると、参加者は前回の174人から248人に増えたそうです。昼食とポスター発表の会場は混み合う見込みで、バンケット（懇親会）も満席とのことでした。

![参加者248人とバンケットの満席を伝える会場のスライド](/assets/img/posts/20261210/participants.webp)

## ModelRetrievalタスクへの参加

私たちは、学習済みAIモデルを検索する **ModelRetrievalタスク** のうち、「画像から、その画風を表現できるLoRAを探す」という課題に取り組みました。

LoRAは、画像生成AIに特定の画風や表現を追加するための軽量な学習モデルです。数多くのLoRAが公開されており、目的の画風を再現できるものを探すには、たくさんの候補を絞り込む必要があります。

そこで、入力画像とLoRAの内部パラメータ（重み）を直接比較し、その画風に合う候補を順位付けする手法を提案しました。私が実装したのは、画像とLoRAをそれぞれ一つのベクトルにまとめて比較する方法と、画像の領域ごとの特徴をLoRAの層ごとの重みと細かく照らし合わせる方法の二つです。

実験では、細かく照らし合わせる方法が、全体を一つのベクトルにまとめて比較する方法を一貫して上回りました。LoRAに画像を生成させたり、説明文やタグを参照したりすることなく、入力画像と内部の重みからモデルを探せる可能性を示しました。こうした結果を、筆頭著者として論文にまとめました。

## 成果報告会での発表

12月9日のModelRetrievalセッションでは、タスクオーガナイザーのファム・フーロン先生が、タスクの概要を説明する中で、LoRAの重みを手がかりにモデルを探すアプローチを興味深い取り組みとして紹介してくださいました。

Shizud-AIチームの口頭発表では、事前に用意したスライドを使い、二つの手法の違いと実験結果を英語で紹介しました。発表後には、ファム先生から手法を改善するための具体的なヒントを、共同オーガナイザーの三林先生からはコンペに取り組むうえで意識しておくとよい点を教えていただきました。

いただいた助言は研究室でも共有したいと思います。2028年のNTCIR-20に向けて、後輩たちが課題に取り組む際のヒントになればうれしいです。

ポスターセッションでは、大江君が中心になって作ってくれたポスターを使って、手法の詳しい仕組みや今後の展開について参加者と意見を交わしました。

![ModelRetrievalタスクの発表ポスターの前に立つ金田](/assets/img/posts/20261210/poster.webp)

これまで国際会議では英語で口頭発表をしてきました。海外の研究者の方に英語でポスター発表をするのは、今回が初めてでした。

ポスターの前に立っていると、通りがかった方がふと足を止めて、「ここ、どうなってるの？」と自然に声をかけてくれました。口頭発表の質疑応答よりも気軽な雰囲気で、そのぶん、会話の流れに合わせてその場で英語で答えるのにはかなり緊張しました。何人かと話すうちに、どの部分に興味を持ってもらえたのかが見えてきて、私もやり取りを楽しめるようになりました。

今回の口頭発表では、**Best Oral Presentation Award** をいただきました。詳しくは、[NTCIR-19受賞報告](/%E7%99%BA%E8%A1%A8/2026/12/11/NTCIR19Award.html)をご覧ください。

## 書誌情報

- **Shizud-AI at the NTCIR-19 ModelRetrieval Task: Weight-Based Image-to-LoRA Retrieval with Global and Token-Level Matching**, Yuro Kanada, Yuma Oe, Daichi Sugita, Yoshiyuki Shoji, Proceedings of the 19th NTCIR Conference on Evaluation of Information Access Technologies, pp. 523–530, 2026. [[論文PDF]](https://research.nii.ac.jp/ntcir/workshop/OnlineProceedings19/pdf/ntcir/03-NTCIR19-MODELRETRIEVAL-KanadaY.pdf){:target="_blank"} [[DOI]](https://doi.org/10.20736/0002002554){:target="_blank"}

NTCIR-19の詳細は、[公式サイト](https://research.nii.ac.jp/ntcir/ntcir-19/){:target="_blank"}をご覧ください。
