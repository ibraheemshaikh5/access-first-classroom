# Final presentation script · The Heat · Access-First Classroom

- **Slides:** https://ibraheemshaikh5.github.io/access-first-classroom/slides.html (arrow keys to move, **S** for notes and timer)
- **Platform (live demo):** https://ibraheemshaikh5.github.io/access-first-classroom/
- **Checklist:** https://ibraheemshaikh5.github.io/access-first-classroom/checklist.html

**Target: 8 minutes. Hard cap: 10.** About 1,070 spoken words at about 140 words per minute (7:40), plus about 50 seconds of clicking, pauses, and audio in the demo.

How to read the cues: **[CLICK]** = next slide. **[PAUSE]** = a full breath, one or two seconds. Lines in *italics inside brackets* are stage directions; don't read them aloud. Every speaker describes what's on the slide out loud, so the talk works for someone who can't see the screen. The script itself is our transcript: print a copy for anyone who wants to read along.

Fill in names: Speaker 1 = ________ · Speaker 2 = ________ (suggested: Ibraheem, who ran the caption test) · Speaker 3 (demo driver) = ________ · Speaker 4 (demo narrator) = ________

| Time | Move | Speaker | Slides |
|---|---|---|---|
| 0:00–0:45 | 1. The learner | Speaker 1 | 1–2 |
| 0:45–1:45 | 2. The problem | Speaker 1 → 2 | 3–4 |
| 1:45–3:00 | 3. The evidence | Speaker 2 | 5–7 |
| 3:00–5:30 | 4. The artifact (live demo) | Speakers 3 + 4 | 8, then laptop |
| 5:30–7:05 | 5. The Big Question | Speaker 4 → 1 | 9–11 |
| 7:05–7:30 | Close | Speaker 1 | 12 |
| 7:30– | Q&A | All | (see section 4) |

---

### SPEAKER 1 · Moves 1–2 · 0:00–1:05

*[Slide 1 is up before we start: "Meet Maria."]*

Meet Maria. **[PAUSE]**

On the screen is her name, next to a drawing of a student at a desk with a laptop that says "EN."

Maria is a ninth grader. Her family moved here from El Salvador two years ago. She speaks Spanish at home, she's learning English, and she loves math.

This fall, her biology class started using a new AI reading tool. It only works in English. So Maria copies one sentence at a time into Google Translate, reads it in Spanish, and goes back for the next one. She knows the science. She just can't get to it. **[PAUSE]**

**[CLICK → Slide 2: orange slide, one line of white text]**

Maria isn't behind. The tool is. **[PAUSE]**

**[CLICK → Slide 3: timeline]**

Here's what we set out to change. On the slide is a timeline with four boxes. A district adopts an AI tool. It rolls out to every classroom. It fails a student like Maria. Then a teacher patches it by hand.

What's missing? Nobody checked whether it works for English learners, or for students with IEPs or 504 plans, until it was already in the room.

*[Hand off to Speaker 2.]*

---

### SPEAKER 2 · Moves 2–3 · 1:05–3:00

**[CLICK → Slide 4: Daniel and "An education debt"]**

And it's not only Maria. Daniel is a ninth grader too. He's blind, and he uses a screen reader, which reads the screen out loud. If a tool isn't built for that, he can't even find the question.

On the right of the slide is an idea from Gloria Ladson-Billings, one of our course readings: this is an education debt that schools owe students, not a deficit in them. Maria and Daniel are strong learners facing barriers.

So our driving question: how should high schools adopt AI tools so that students who don't fit the tool's "default" learner get the same access as everyone else, from day one?

**[CLICK → Slide 5: two cards]**

What did we find? On the left: when we audited Gradescope, it assumed a student who can see the screen and writes in English, with no real alternative for anyone else. On the right: who that "default" leaves out. Maria needs Spanish and accurate captions. Daniel needs every button and image to have a name. Those are the two students our prototype follows.

But we wanted to see it ourselves, on real class material.

**[CLICK → Slide 6: caption bars]**

Ibraheem read a ninth-grade photosynthesis passage out loud into YouTube's auto-captions. On the slide are two black caption bars. **[PAUSE]** "Chlorophyll" became "chloro fill." **[PAUSE]** "Stomata" became "stoma ta." Those are the two words most likely to be on Maria's test.

Then we tried Google Translate. The first time, the Spanish was understandable, but in two places it swapped the biology term for an everyday word. When we ran our current passage through it, it kept every term. So it's hit or miss, and you can't tell which day you'll get. That's why a person still has to check. You'll see those caption errors again in a minute, in our prototype.

**[CLICK → Slide 7: one quote and four counts]**

We also asked students directly. Our survey only has two responses so far, so this is a small sample, not a statistic. But they lined up with our test. On the slide is one student's answer and four counts. Both said AI tools use language that's too complicated, and both asked for translation. Both had seen an AI tool fail a student's learning needs. Neither thought schools do enough to teach students how to use accessibility features. And both said schools should protect students' personal information first, which is why our profile defaults to "Only me." When we asked what AI tools should improve, one student wrote: "translation options and ability to adjust the screen."

**[CLICK → Slide 8: black slide]**

So we built what this should look like.

*[Hand off to Speakers 3 and 4.]*

---

### SPEAKER 3 · Move 4, demo driver · 3:00–5:30

You say almost nothing. You drive the laptop. Practice this exact click path until you can do it without notes.

Before the talk: prototype open in Chrome at `index.html`, on the welcome screen, volume up, Spanish voice checked (see section 10). Do **not** run kiosk mode during the talk.

1. *(Speaker 4: "...works with real screen readers.")* Click **Maria**.
2. *(Speaker 4: "Watch the captions.")* Click the **play button** on the video. Wait for "chloro fill" to highlight (about 8 seconds).
3. *(Speaker 4: "This is what Maria gets today.")* Click **Turn on access profile →**.
4. *(Speaker 4: "Hold on to that one.")* Click **Show me the same question →**.
5. In **Listen**, set **Language** to **Español (EE. UU.)**, press **▶ Play**, let it run about 5 seconds, then press **❚❚ Pause**.
6. Scroll to **Question 1**. Click the **Label the leaf** tab, then **Chloroplast**.
7. Scroll down. Click **Next: the Access Check →**.
8. Press **P**, then click **2 · Daniel: how it works today**.
9. *(Speaker 4: "Close your eyes for five seconds.")* Click **Simulate screen-reader view**. Let it play.
10. *(Speaker 4: "That's Daniel's default tool...")* Click **Hear the access-first version**. Let it play through the question and two answer choices, then press **Esc**.
11. *(Speaker 4 holds up the checklist.)* Switch the projector back to slides.

If anything breaks: open the live site (ibraheemshaikh5.github.io/access-first-classroom) on a second laptop or phone and keep going. If nothing works, Speaker 4 says: "The laptop's being stubborn, so let us describe it," and narrates the same screens out loud.

---

### SPEAKER 4 · Move 4 narration · 3:00–5:30, then Move 5 · 5:30–6:45

*[Projector switches to the laptop.]*

This is our prototype. It's a real web page, not a mockup, so it works with real screen readers.

*[S3 clicks Maria.]*

This is how it works today: a made-up product that looks like a lot of real ones. Purple header, "AI-powered" badge, small gray text, all in English.

*[S3 plays the video.]*

Watch the captions. **[PAUSE until "chloro fill" is highlighted]** "Chloro fill." "Stoma ta." The real errors from our test. This is what Maria gets today.

*[S3 clicks "Turn on access profile."]*

Here's Maria's access profile. Every feature is already on, for every student. No diagnosis, no IEP. Nobody has to prove they deserve captions, and that protects students whose needs were never formally identified.

And "Who can see your profile?" defaults to "Only me." Hold on to that one.

*[S3 clicks "Show me the same question."]*

Same question. Now it's English and Spanish side by side, and the science words stay science words: clorofila, cloroplasto, estomas.

*[S3 plays read-aloud in Spanish for about 5 seconds.]*

That's read-aloud in Spanish. The captions now say "chlorophyll," checked by a teacher. AI does the first pass. A person checks it.

*[S3 clicks "Label the leaf," then "Chloroplast."]*

Maria can choose an answer, type it in either language, say it, or label the diagram. The feedback comes back in both languages.

*[S3 clicks "Next: the Access Check."]*

This is the Access Check, and it's honest. Only two rows say "Tested": captions and translation, because those are the tests we actually ran. Captions failed. Translation failed once and passed once.

*[S3 jumps to Daniel.]*

Now Daniel. Close your eyes for five seconds.

*[S3 starts the simulation. The laptop says "button, button, button," then nothing.]*

That's Daniel's default tool: buttons with no names, and a question drawn as a picture.

*[S3 clicks "Hear the access-first version."]*

Same question. Now he can hear it.

*[Hold up the printed checklist.]*

And this is for anyone choosing classroom tools: the Access Check. Ten questions, in English, Spanish, and large print.

*[Projector back to slides.]* **[CLICK → Slide 9: curb cut and two definitions]**

Our position on the Big Question: design from the margins first. Designing for the average means designing for nobody. On the slide is a curb cut, the sidewalk ramp built for wheelchairs that now helps everyone with a stroller or a suitcase. Captions and read-aloud work the same way. Build them for Maria and Daniel, and they help the tired or distracted student too.

"Human" means the teacher who knows the student makes the final call, not the AI. "Just" means no student should have to fight for access after a tool arrives.

**[CLICK → Slide 10: three tradeoff cards]**

Our design has costs, and we'll say them out loud. Three cards. One: the check slows adoption. But Maria already waits. She just waits after the tool is failing her. Two: human checks cost teacher time, which could favor well-funded schools. So we keep the check short and ask the district or vendor to pay for it. Three: any record of accommodations can leak. The PowerSchool breach exposed IEP and disability information for millions of students. So the default is "Only me," and we store only on/off settings. But then a student could hide their profile from a teacher who needs it for their IEP. We let the student decide, and we know that's a real tension.

*[Hand off to Speaker 1.]*

---

### SPEAKER 1 · End of Move 5 and Close · 6:45–7:30

**[CLICK → Slide 11: "What our design doesn't do (yet)"]**

Here's what our design doesn't do. A checklist tells a school whether a tool is accessible. It doesn't make the tool accessible. If every tool fails, Maria keeps her ESOL teacher and the vendor gets a fix list, but that's still a gap. It doesn't reach Aaliyah, who has no internet at home, or schools without ESOL staff. And we didn't design for every disability.

The same check helps students like Sofia, Jordan, and Eli. But we built it for Maria first, on purpose.

**[CLICK → Slide 12: orange slide, the position line]**

Making education more advanced doesn't make it more equitable by default. **[PAUSE]**

Equity has to be checked before the tool reaches Maria, not after. **[PAUSE]**

Come try it at our table, leave a sticky note, and take a checklist home. Thank you.

*[Stop. No summary. Take questions.]*

---

### If the demo breaks

There are no backup slides. Instead:

1. **Second device:** have the live site open on a second laptop or a phone before the talk: https://ibraheemshaikh5.github.io/access-first-classroom/ Pick up the click path where it broke.
2. **No device works:** Speaker 4 says **"The laptop's being stubborn, so let us describe it,"** then reads the same narration and describes each screen out loud:
   - **Default tool:** "A purple app called Nimbus Reader. The caption says 'a green pigment called chloro fill.' Small gray English text, and one box to type your answer."
   - **Access profile:** "Six switches, all on, for every student. 'Who can see your profile?' is set to 'Only me.'"
   - **Access-first:** "The same sentence in English and Spanish, clorofila highlighted. The caption now says chlorophyll, with a teacher-check badge."
   - **Daniel:** "Close your eyes. Default tool: button, button, button, then nothing. Ours: Question 1, what does chlorophyll do in a leaf, and the answer choices."
