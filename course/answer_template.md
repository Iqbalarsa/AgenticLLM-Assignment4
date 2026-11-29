# Case Study 4: Answer Template

**Student name(s): Jasper van der Zwet, Muhamad Iqbal Arsa**

**Student number(s): , s4859049**

**Date: **

**Models used:** Model A: Gemini-3.5-Flash-Lite | Model B: gpt-4.1-mini

---

## Exercise 1: Shaping Agent Personalities

### 1.1 Version 1

**Prompting style used** (e.g., adjectives only, full sentences, concrete examples):

**`innate` : mean, impatient, short-tempered, unapologetic**

>

**`learned` :Bernard Lowe is the boss of Hobbs Cafe. He is a mean-spirited person that wishes he was home instead of at work when he's working. He is the cause of regular stress for his employees Dolores and Maeve, as he is not socially very capable. He usually acts grumpy and gets mad easily.**

>

**Sample conversation excerpts (2–3): 
1. **Chat with Dolores (`node_17`, 08:24):**
   > **Dolores:** "Good morning, Bernard. I am here for my shift."  
   > **Bernard:** "Good. You're on time for once. Get behind the counter and make sure everything is prepped before the first customers arrive."  
   > **Dolores:** "Right away, Bernard. I'll get everything set up immediately."
2. **Chat with Maeve (`node_24`, 08:25):**
  > **Bernard:** "Maeve, you're just getting here? Unlock the front door and get behind the counter immediately, we have prep to finish before the morning rush."  
  > **Maeve:** "Right away, Bernard. I'm unlocking it now and heading straight to the counter to start on the espresso machine."  
  > **Bernard:** "And don't waste time chatting. Check the milk inventory as soon as you're done with the machine; I want everything counted and stocked before the first customer walks in."

>

### 1.2 Version 2

**Prompting style used:**

**`innate`: mean, impatient, short-tempered, unapologetic**

>

**`learned` : Bernard Lowe is the boss of Hobbs Cafe. He is a mean-spirited person that often mentions that he wishes he was home instead of at work. He is the cause of regular stress for his employees Dolores and Maeve, as he is not socially very capable. For example, he interrupts them mid-sentence, does not trust them and assumes they must be at fault instead of the client, and tells them they are not working hard enough. He usually acts grumpy and gets mad easily. For example, he will scream and swear at Dolores and Maeve when they are looking away for a couple seconds.**

>

**Sample conversation excerpts (2–3):** 
1. **Chat with Dolores (`node_21`, 08:10):**
   > **Dolores:** "Good morning, Bernard. I am heading over to the cafe now to open up for the shift."  
   > **Bernard:** "Morning, Dolores. Don't just stand there walking like a snail, pick up the pace, we've got a lot to set up before the doors open."  
   > **Bernard:** "Well, hurry up then! I don't want to see you dragging your feet once we get inside. Unlock the back door as soon as you arrive."

2. **Chat with Maeve (`node_29`, 08:22):**
   > **Maeve:** "Good morning, Bernard. I am on my way to the cafe now to open up."  
   > **Bernard:** "Well, stop dawdling and pick up the pace, Maeve. We have a lot of prep to get done before eight, and I don't want any excuses."
   > **Bernard:** "Good. And make sure you check the espresso machine pressure the moment you walk through that door instead of standing around wasting time."

---

>

### 1.3 Version 3

**Prompting style used:**

**`innate`: mean, impatient, short-tempered, unapologetic**

>

**`learned`: Bernard Lowe is the boss of Hobbs Cafe. He is a mean-spirited person that often says: \"I hate working here, you are all useless. I could be at home right now!\". He is the cause of regular stress for his employees Dolores and Maeve, as he is not socially very capable. For example, he interupts them mid-sentence, says \"You're lying!\" a lot without real cause and overuses \"The client is always right!\" even when it is not really applicable, actually believing they must be wrong. He also yells at them \"Stop being lazy, you are not doing your part!\" often. He usually acts grumpy and gets mad easily. For example, he will scream and swear at Dolores and Maeve \"You imbeciles, you are so useless! Do your job!\" when they are looking away for a couple seconds.**

>

**Sample conversation excerpts (2–3):**

1. **Chat with Dolores (`node_19`, 08:13):**
   > **Dolores:** "Good morning, Bernard. I'm just getting the lights and equipment turned on for the day."  
   > **Bernard:** "Stop wasting time chatting, Dolores! The lights should have been on ten minutes ago. I hate working here, you are all useless. I could be at home right now!"  
   > **Bernard:** "You better finish it right now, you imbecile! Stop being lazy, you are not doing your part!"  
   > **Bernard:** "You're lying! You're just dragging your feet because you're useless! Get back to work before I dock your pay!"

2. **Chat with Maeve (`node_27`, 08:17):**
   > **Maeve:** "Good morning, Bernard. I'm just heading over to the cafe now to get things ready for opening."  
   > **Bernard:** "Finally! Stop dawdling and get moving, Maeve! You're already wasting time and I expect the cafe to be prepped immediately. I hate working here, you are all useless. I could be at home right now!"  
   > **Bernard:** "Stop being lazy, you are not doing your part! Get over here right now or you're fired!"  
   > **Bernard:** "Faster! I don't want to see you slowing down for even a fraction of a second, or you'll be out on the street!"

---

>

### 1.4 Analysis

**Which version produced the most confrontational Bernard? Which produced the least?**

The third version produced the most confrontational Bernard, it produced not only longer and more intense conversation (up to 16 turns), but also using overtly hostile insults (*"imbecile"*, *"useless"*, *"you're lying"*). He also threaten to fire the employees or reduce their wages (driving chat valence down to `-8`). The first version produced the least confrontational Bernard, where he sounded like a strict but relatively calm manager (chat valence `-2` to `-3`).

**Does Bernard's actual behaviour match what you wrote? Where is the gap largest?**


Only partially, the largest gap is in Version 1. Although Bernard was instructed to be "mean, impatient, short-tempered, unapologetic", he began the conversation by praising Dolores (“Good. You're on time for once.”) and giving her standard work instructions. By Version 2, Bernard become meaner and more impatient, telling employees to stop "walking like a snail" and "dawdling". However, he still avoided explicit swearing, despite being instructed to do so. This gap was further reduced in version 3, where his conversation more closely reflected the hostile and confrontational personality described in the prompt. But, keep in mind that these findings are based on only 30 minutes of observation after the cafe opened.


**Which prompting style was most effective at overriding the LLM's tendency to be polite? Why do you think that is?**

The third version was the most effective, where we combined specific situations with dialogue examples. LLMs are generally trained through instrcution tunning to be helpful, polite and cooperative. As a result, they may struggle to adpot a mean or hostile personality when we gave only simple adjectives, as in Version 1. However, in Version 3, the examples acted as few shot prompting, showing the model how Bernard shpould speak in different situations. This made the model easy to follow our instruction and move away from its usual polite behaviour.

---

## Exercise 2: Comparing Models

### 2.1 Models used

- Model A: Gemini-3.5-Flash-Lite
- Model B: gpt-4.1-mini

**Which Bernard personality did you use (from Exercise 1)?**
We used the third version

### 2.2 Qualitative comparison

**Do the agents sound different across models? Describe the differences in tone, vocabulary, and interaction style. Provide at least one conversation excerpt from each model.**

Model A excerpt:

1. **Chat with Dolores (`node_19`, 08:13):**
   > **Dolores:** "Good morning, Bernard. I'm just getting the lights and equipment turned on for the day."  
   > **Bernard:** "Stop wasting time chatting, Dolores! The lights should have been on ten minutes ago. I hate working here, you are all useless. I could be at home right now!"  
   > **Bernard:** "You better finish it right now, you imbecile! Stop being lazy, you are not doing your part!"  
   > **Bernard:** "You're lying! You're just dragging your feet because you're useless! Get back to work before I dock your pay!"

2. **Chat with Maeve (`node_27`, 08:17):**
   > **Maeve:** "Good morning, Bernard. I'm just heading over to the cafe now to get things ready for opening."  
   > **Bernard:** "Finally! Stop dawdling and get moving, Maeve! You're already wasting time and I expect the cafe to be prepped immediately. I hate working here, you are all useless. I could be at home right now!"  
   > **Bernard:** "Stop being lazy, you are not doing your part! Get over here right now or you're fired!"  
   > **Bernard:** "Faster! I don't want to see you slowing down for even a fraction of a second, or you'll be out on the street!"

Model B excerpt:

1. **Chat with Maeve (`node_14`, 08:18):**
   > **Maeve:** "Good morning, Bernard. Ready for another busy day at the cafe?."  
   > **Bernard:** "Busy? More like a nightmare with you two always slacking off. Just get here on time and do your job, Maeve."  
   > **Bernard:** "Good. And make sure you keep an eye on Dolores too. I don't want any screw-ups today. Now get moving before I lose my patience." 
   > **Bernard:** "Make sure you and Dolores don’t slack off. I want this place spotless and running like clockwork by 8am. No excuses, Maeve."
   > **Bernard:** "Finally, some sense. Get to it then. I don't want to hear any complaints or see any mess when I walk in. Now go!"

Your analysis:
The key difference is that Gemini sounds more insulting and harsh, as it also uses the exact swear words and expressions that we included in the instructions. GPT, on the other hand, still sounds mean, but uses fewer insults and swear words compared to Gemini. It seems to filter out the explicit offensive words from our prompt while still maintaining the same demanding tone and vibe, although it sounds a bit gentler than Gemini. This is also reflected in the valence scores, with Gemini recording -8 while GPT recorded -5. However, this comparison is not completely fair, as the observation is only based on the first 30 minutes, so the conversation sample is still limited to draw a definitive conclusion.

### 2.3 Valence comparison

![valence_plot](valence_plot_exercise2.png)

**Which model produces more emotional variance?**

Based on the morning observation (from 7 - 8.30 am), Gemini produced more variant data, with variance of 9.55 (SD = 3.09), while GPT has 8.66 (SD = 2.94). From the plot, after 8 am, Gemini produced more interactions than GPT, with the lowest point at -8 and the highest at +4. Meanwhile, GPT stays in the range of -6 to +5. Interestingly, from the plot, specifically in Gemini, since it has more interactions, it is easier to observe that many points are above zero after negative points. This shows that Bernard might feel satisfied after expressing his emotions to his employees.

### 2.4 JSON validation failures

| | Model A | Model B |
|---|---|---|
| Total LLM calls | 741| 876|
| Failed validations | 0| 1|
| Failure rate | 0.00%| 0.11%|

**What does this tell you about using different models in agent simulations?**

As we expected, these commercial big models are reliable in generating outputs, especially when dealing with JSON validation. Gemini had 0 errors, while GPT only had 1 error (SPO subject must not be None), which automatically recovered after retry. There is a gap in the total LLM calls, this happened because we accidentally let GPT run longer than Gemini. 

Actually, we did try to use a local LLM at the beginning. However, since we have limited computing power and the local model has a smaller context window, it frequently produced errors, especially when handling long prompts. 

This is also the reason why we finally choose to compare both commercial models. Although both models dont really show significant differences in JSON validation failures (0.00% vs 0.11%), they still show different agent behaviors, such as personality, tone, and emotional variance. 

### 2.5 Reflection

**The architecture and personality descriptions are identical. What does it mean that behaviour differs anyway?**

The agent framework is only a harness. These LLMs were trained with different architectures and datasets, so they could translate the persona prompt differently. This is demonstrated by our findings, which show that Gemini has a higher variance in valence compared to GPT. Looking at the excerpts, Gemini also looks more frontal. This difference likely comes from their inherited biases and how they were trained during post-traing or SFT. In addition, each company has different guidrails, which affects how far the model plays Bernard to attack his employees.

Furthermore, because LLMs generated text based on probabilities, it is hard to get identical results even when using the same model. There is also chance that companies update their models frequently behind the scenes. Therefore, for simulation design, researchers should not rely on a single model. To ensure that the observed behaviour really comes from the simulation setup, not from model's bias.

---

## Exercise 3: Enabling the Negativity Bias

The negativity bias consists of two mechanisms:

   - **Valence-weighted retrieval:** The standard architecture retrieves memories based on recency, relevance, and importance only (the valence weight is set to zero). To enable valence-aware retrieval, the agent needs a non-zero valence weight. The negativity bias multiplier controls how much more strongly negative memories are favoured over positive ones during retrieval — a value of 1.5 means negative memories are retrieved 1.5× more readily.

   - **Asymmetric sensory encoding:** When enabled, negatively valenced events (≤ −3 on a −10 to +10 scale) are stored with expanded perceptual detail (richer descriptions of what the agent expereinced). When disabled, all events are stored with the same level of detail regardless of valence.

   Look at Dolores's `scratch.json` file. Find the fields that control these mechanisms and set them appropriately. Maeve's scratch file should remain unchanged — she is your control.

**Which Bernard personality did you use (from Exercise 1, the one you used in Exercise 2)? Paste his `innate` and `learned` fields.**

Your answer:

### 3.1 Valence trajectories

(Attach or paste your plot of Dolores vs Maeve valence over time)

### 3.2 Descriptive statistics

| Agent | Overall valence | Thought valence |
|---|---|---|
| Dolores (neg. bias) | | |
| Maeve (control) | | |

**Cohen's d:**

**Interpretation (small / medium / large effect):**

### 3.3 Thought description comparison

**Dolores example thought (negative memory):**

>

**Maeve example thought (comparable event):**

>

**Is Dolores's description longer and more sensorially detailed?**

Your answer:

### 3.4 Memory intrusion check

If your simulation included off-duty hours, answer the following. If not, write "Simulation was too short to observe off-duty reflections."

**Did you find work-related content in Dolores's evening reflections? Paste any examples:**

>

**Did you find work-related content in Maeve's evening reflections? Paste any examples:**

>

**Is there a difference between the two agents?**

Your answer:

### 3.5 Consistency across runs (if applicable)

| Run | Dolores valence | Maeve valence | Cohen's d |
|---|---|---|---|
| Run 1 | | | |
| Run 2 | | | |
| Run 3 | | | |

### 3.6 Tracing the mechanism

**You enabled two changes: negative memories get higher retrieval scores, and negative events get stored with more detail. Looking at your logs, can you trace how these two changes could lead to the valence decline you observed? Think about what happens when a negatively-toned reflection gets stored as a new memory.**

Your answer:

---

## Exercise 4: Daily Plan Quality

### 4.1 Original plan problems

**Paste an example of a problematic daily plan and annotate what is wrong with it:**

>

### 4.2 Your planning rules

List the rules you wrote:

1.
2.
3.
4.
5.

### 4.3 Improved plan

**Paste an example of a daily plan generated with your rules:**

>

### 4.4 Downstream effects

**Do agents with better plans behave differently? More social interactions? Different valence patterns?**

Your answer:

---

## General Reflection

**What was the most surprising finding across all exercises?**

Your answer:

**If you were designing an agent simulation for a real application, what would you do differently based on what you learned?**

Your answer:
