---
id: ai-beyond-text/01-what-multimodal-means
title: "Beyond text: what multimodal AI is"
level: beginner
estimatedMinutes: 15
objectives:
  - Explain in plain words what "multimodal" AI means
  - Tell what an AI tool can take in from what it can produce
  - Recognise that the same strengths and weaknesses as text apply to images, sound and video
prerequisites: []
---

## Key ideas
1. **A "modality" is a kind of information**: text, images, sound (speech, music) and video.
   An AI tool is called *multimodal* when it can work with more than one of them, for example
   read a photo and answer in text, or turn your spoken words into a written summary.
2. **What goes in is not what comes out.** Some tools *understand* a modality (they can read a
   photo, listen to a recording), others *generate* it (they make a picture, a voice, a video
   clip), and some do both. A chat assistant that describes your photo may still be unable to
   draw one, and an image generator may not be able to answer questions. Look at what your tool
   accepts and what it can return.
3. **Under the hood, it is the same idea as text.** The model has learned patterns from huge
   numbers of examples: images with their captions, recordings with their transcripts, videos
   with their descriptions. It then predicts what fits your request. It does not "see" or
   "hear" like a person; it matches patterns it learned.
4. **So the same habits apply.** A multimodal model can be confidently wrong, just like a text
   model (covered in Using AI Safely and Wisely): it can misread a sign in a photo, mishear a
   name or draw a detail that was never asked for. A clear request still beats a vague one
   (covered in Prompting Basics), and anything important is still worth checking.
5. **Often several tools work together.** A "voice assistant" may turn your speech into text,
   send that text to a language model, then read the answer aloud with a synthetic voice. A
   chat assistant may hand your picture request to a separate image model. Knowing this helps
   you guess where a mistake came from: a misheard word, a misunderstood request or a poor
   drawing.

## Teaching notes
- Start by asking the learner which non-text AI features they have already met: photo search
  on their phone, live captions, a voice assistant, an image made by AI, a "describe this
  picture" button. Build the lesson on their examples.
- Analogy that works: a translator who can read several languages but only write in one.
  Understanding a modality and producing it are different skills, so a tool can have one
  without the other.
- Common misconception: "if it can describe my photo, it sees what I see". It reads patterns,
  and it can miss or invent details, especially small text, counts and positions (lesson 2).
- Common misconception: "AI images and voices are recordings of something real". They are
  predictions: new pictures and sounds that fit the request, which is why they can look real
  and still be false.
- For experienced learners, move fast through ideas 1–3 and spend the time on idea 5: ask them
  where a voice assistant's wrong answer could come from.
- Keep the lesson tool-agnostic: features and names change quickly. Say "your assistant" or
  "an image generator" rather than naming a product.

## Check your understanding
1. In your own words, what does "multimodal" mean for an AI tool?
   Good answer: it can work with more than one kind of information (text, images, sound, video), for example read an image or listen to speech, not only text.
2. A friend says: "My chat assistant described my holiday photo perfectly, so it will surely make me a poster too." What would you tell them?
   Good answer: understanding images and generating them are different abilities; a tool can do one without the other, so they should check whether their tool can generate images.
3. Why should you still check what a multimodal AI tells you about an image or a recording?
   Good answer: it predicts from learned patterns and does not see or hear like a person, so it can be confidently wrong, misreading or inventing details, just like a text model.
4. You ask a voice assistant "What time is my flight to Lyon?" and it answers about a flight to Lille. Name two places in the chain where the mistake could have happened.
   Good answer: any two of: the speech-to-text step misheard "Lyon"; the language model misunderstood or looked up the wrong thing; the information it used was wrong. Mentions that several tools are chained.

## Completion criteria
The learner answered questions 1, 2 and 4 correctly (with help if needed), and in question 3
explains that the model predicts from patterns and can be wrong.

## Going further
- Live captions and image descriptions as accessibility features: how people with low vision
  or hearing loss use multimodal AI every day.
