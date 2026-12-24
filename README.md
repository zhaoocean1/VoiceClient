![VoiceClient — A Client Simulation Framework for Counselor Training. Waveforms of two deliveries of the same Mandarin sentence, lasting 3.60 and 4.32 seconds.](voiceclient.svg)

<p align="center">
  <a href="#why-context-matters"><strong>Case study</strong></a> &nbsp; · &nbsp;
  <a href="#how-it-works"><strong>Framework</strong></a> &nbsp; · &nbsp;
  <a href="#bilingual-transcripts"><strong>Conversations</strong></a> &nbsp; · &nbsp;
  <a href="#expert-evaluation"><strong>Evaluation</strong></a>
</p>

**VoiceClient** simulates a Mandarin-speaking client for counselor training. Trainees can practice noticing when a client starts to open up, challenges an interpretation or wants to leave a topic alone.

A client can feel calmer and still want to keep something private. VoiceClient separates **what a client knows** from **what they are ready to share**. It follows the exchange turn by turn, using both emotion and conversational intent to plan how each reply should sound.

<details>
<summary><strong>中文简介</strong></summary>

VoiceClient 是面向心理咨询师训练的普通话来访者模拟系统。初学者可以借此练习判断来访者的意愿。对方是想继续说、需要一点时间，还是希望先把话题放下？

模拟来访者有自己的经历，也会记住之前的谈话。系统把“知道什么”和“愿意说多少”分开处理。每轮回答确定后，系统结合双方的发言更新心理状态，再根据来访者的情绪、表达意图和这句话在当下的作用，规划语气、节奏与停顿。

</details>

## Why context matters

In **S06**, a parent worries that their child stays up late doing homework. The two waveforms above show the parent saying exactly the same words twice.

> 我还没想好具体怎么问，怕问多了老师觉得我事多。<br>
> *I still haven't figured out how to ask. I'm afraid the teacher will think I'm making a fuss if I ask too many questions.*

| Turn | What the counselor does | How VoiceClient plans the reply |
| --- | --- | --- |
| **14** · 00:13.3 | Asks whether the parent plans to speak with the teacher about homework. | **Uncertainty** calls for a hesitant delivery, as if weighing an answer. |
| **15** · 00:33.5 | Suggests specific words the parent could use. | **Topic refusal** calls for a clear ending that signals a boundary. |

Both replies have the same emotion cue (*slightly dissatisfied*) and expression intent (*guarded reply*). What changes is the dialogue act VoiceClient assigns to the sentence in light of the counselor’s last remark.

**If you were the counselor, would you suggest another way to ask or give the parent room to set the topic aside?**

## How it works

![One turn in VoiceClient. The client selects and verifies a reply, updates their state from both speakers’ words and plans how to deliver the reply.](framework.svg)

**The client chooses what to share.** VoiceClient transcribes the counselor’s speech and draws on the client’s profile, memories and prior state to draft a reply. It checks the draft against known facts and disclosure limits. A brief answer or a refusal can be a valid response.

**Both sides of the exchange shape the next state.** Once the reply is final, VoiceClient uses the counselor’s words and the client’s verified reply to update seven dimensions. Trust, defense and working alliance describe the relationship. Anger, anxiety and sadness track emotion. Fatigue tracks the client’s energy over the session.

**The updated state guides the voice.** VoiceClient selects the strongest of the three emotions and adjusts its intensity to reflect how openly the client tends to express it. Expression intent shapes the speaking style, while the dialogue act guides delivery of the specific sentence. A speech synthesizer uses the same reference voice throughout the session. The updated state and verified memories carry into the next turn.

## Bilingual transcripts

Both speakers are simulated. Open a recording and expand the transcript below it to follow the conversation in Mandarin and English. Timestamps start at the beginning of each clip. The 0.32-second pauses between speakers were added for playback.

### S02 · Late to the morning meeting / 早会迟到

[**S02.wav**](S02.wav) &nbsp; · &nbsp; 32.8 s &nbsp; · &nbsp; Turns 10–12 &nbsp; · &nbsp; [Download WAV](S02.wav?raw=true)

A crowded subway delayed the client. The meeting had already started when they walked in.

<details>
<summary><strong>Mandarin &amp; English transcript · 中英对照</strong></summary>

**Counselor · Turn 10** &nbsp; `00:00.0`

Looking back on it now, do you feel even a little better?<br>
那现在再回头想这件事，有没有稍微轻松一点了？

**Client · Turn 10** &nbsp; `00:03.9`

I guess so.<br>
还行吧。

**Counselor · Turn 11** &nbsp; `00:04.9`

That’s good. You don’t have to make that feeling of helplessness go away completely. It’s okay to let it fade little by little.<br>
那就好，不用非得把这点无奈彻底抹掉，慢慢淡下去也没关系。

**Client · Turn 11** &nbsp; `00:10.4`

Yeah. I’m still pretty frustrated about this morning’s commute, though.<br>
嗯，就是早上那趟路，我到现在还觉得挺憋屈的。

**Counselor · Turn 12** &nbsp; `00:15.1`

You were packed in so tight you could barely move, and you had an important meeting to get to. It makes sense that the frustration would linger. You don’t have to rush to shake it off.<br>
被挤得身不由己，还赶上重要的会，这份憋屈本来就该多留一会儿，不用急着赶跑它。

**Client · Turn 12** &nbsp; `00:22.2`

Mm… It wasn’t just the crowding. What really got to me was walking in and seeing everyone looking at their phones or talking. I was the only one standing there in the doorway. That felt… pretty awful.<br>
嗯……其实也不光是挤。主要是我进门的时候，大家都在看手机或者说话，就我一个人站在门口，那个感觉……挺难受的。

> **For practice** · When does the client shift from describing the crowded commute to explaining what hurt about arriving late?

</details>

### S03 · What counts as initiative? / 实习评语

[**S03.wav**](S03.wav) &nbsp; · &nbsp; 50.5 s &nbsp; · &nbsp; Turns 4–5 &nbsp; · &nbsp; [Download WAV](S03.wav?raw=true)

With two weeks left in a clinical internship, the client received a written evaluation that read “lacks initiative.” The supervisor left without explaining.

<details>
<summary><strong>Mandarin &amp; English transcript · 中英对照</strong></summary>

**Counselor · Turn 4** &nbsp; `00:00.0`

It’s hard to stop turning criticism over in your mind when it comes with no explanation. Since you can’t get hold of your supervisor right now, can you think of times during your internship when you took the initiative and he might not have noticed?<br>
这种没头没尾的否定确实容易反复琢磨，既然带教暂时碰不到，或许可以先想想，实习里哪些时刻你觉得自己已经主动做了，但可能没被看到？

**Client · Turn 4** &nbsp; `00:11.7`

I did a lot! I had the charts ready before rounds. When patients asked a question, I’d answer before my supervisor could. When I was on night duty and a patient called out, I was always the first to rush over.<br>And what did any of that count for? All he put on that form were those few words.<br>
做了很多啊。查房的时候我提前把病历夹好，患者问起我比带教还快一步接话。半夜值班有病人叫，我都是第一个冲出去的。<br>可这些算什么呢？在他那张表上，就是这几个字。

**Counselor · Turn 5** &nbsp; `00:25.4`

You did all that, and none of it showed up in your evaluation. Anyone would feel hurt and powerless. Could he mean something different by “initiative” than you do?<br>
这些实实在在的行动明明都在，却没被对应到评价里，换谁都会觉得委屈又无力。会不会他说的“主动性”，和你理解的不太一样？

**Client · Turn 5** &nbsp; `00:35.3`

Different?<br>If he meant something different, he could’ve said so before he wrote it down, couldn’t he? And what did he do? He put the form down and walked off.<br>How am I supposed to guess what counts as initiative in his book? Do I have to take the initiative to chase him down and ask before it counts?<br>
不一样？<br>他要是觉得不一样，他写之前总该跟我说一句吧。结果呢，表往那一放，人走了。<br>你让我怎么猜他心里的“主动性”是什么标准？难道得我主动去追着他问，才算“主动”吗？

> **For practice** · What does the intern want the counselor to understand before considering another interpretation of the evaluation?

</details>

### S06 · Asking the teacher / 家校沟通

[**S06.wav**](S06.wav) &nbsp; · &nbsp; 37.9 s &nbsp; · &nbsp; Turns 14–15 &nbsp; · &nbsp; [Download WAV](S06.wav?raw=true)

The client’s child stays up late doing homework. The counselor first asks how the parent might approach the teacher, then suggests a specific way to ask.

<details>
<summary><strong>Mandarin &amp; English transcript · 中英对照</strong></summary>

**Counselor · Turn 14** &nbsp; `00:00.0`

Right. You don’t have to sit there wondering, “Is my child not trying hard enough?” or “Am I not keeping a close enough eye on things?” Finding out what the school actually expects and how much homework there is might put your mind at ease. Would you like to start by asking the teacher about the daily homework assignments?<br>
是啊，不用自己闷头猜“是不是孩子不够努力”“是不是我没管好”，先把学校的实际要求、作业量的真实情况摸清楚，心里也能踏实点。你是想先从问老师每天的作业安排开始吗？

**Client · Turn 14** &nbsp; `00:13.3`

I still haven't figured out how to ask. I'm afraid the teacher will think I'm making a fuss if I ask too many questions.<br>
我还没想好具体怎么问，怕问多了老师觉得我事多。

**Counselor · Turn 15** &nbsp; `00:17.2`

It’s understandable to hold back if you’re worried the teacher will think you’re making a fuss. You don’t have to ask everything at once. You could start with something specific, like, “My child’s been staying up late doing homework. Are there any assignments we should do first?” That would be a natural way to bring it up.<br>
怕被贴上“事多”的标签，反而不敢开口，这种顾虑特别正常。其实不用一下子问所有，哪怕先从“孩子最近总熬夜写作业，想问问有没有优先级高的任务可以先完成”这类具体的小事说起，也不会显得突兀。

**Client · Turn 15** &nbsp; `00:33.5`

I still haven't figured out how to ask. I'm afraid the teacher will think I'm making a fuss if I ask too many questions.<br>
我还没想好具体怎么问，怕问多了老师觉得我事多。

> **For practice** · What changed in the counselor’s approach between the two identical replies?

</details>

## Expert evaluation

Three psychology experts independently rated 32 simulated sessions across 15 fictional cases without knowing which system produced each one. For **6 cases**, all three versions were available, giving **18 sessions and 242 turns** for comparison. Each case contributed one session per version and had equal weight. Scores range from 1 to 5.

- **Baseline** used the case history and conversation so far, with neutral speech.
- **Frozen** included memory, selective disclosure, reply verification and speech planning, with the client’s state held at its initial values.
- **Full** used the same components as Frozen and updated the client’s state after every exchange.

| Mean expert rating | Baseline | Frozen | Full |
| --- | ---: | ---: | ---: |
| Speech naturalness | 3.11 | 3.55 | **4.28** |
| Speech–context fit | 3.11 | 3.61 | **4.33** |
| Client realism | 3.17 | 3.68 | **4.23** |
| Narrative consistency | 3.11 | 4.13 | **4.37** |
| Response rationality | 3.06 | 3.89 | **4.14** |
| Perceived training utility | 2.94 | 3.91 | **4.25** |

The largest differences between Full and Frozen were in **speech naturalness (+0.73)** and **speech–context fit (+0.72)**. Within each Full session, the emotion cue stayed constant. Even so, the synthesis prompt changed in **58 of 82** consecutive pairs of client replies (70.7%).

These are descriptive ratings of simulated sessions with an AI counselor. Experts chose which recordings to play. Whether listeners can reliably hear the intended shifts and whether practice improves trainees’ skills remain open questions.
