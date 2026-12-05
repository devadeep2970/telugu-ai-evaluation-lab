Error Taxonomy: What AI Gets Wrong in Telugu

This list comes from my ten evaluations of ChatGPT output. Each type has real examples from my own files. The number in brackets is the evaluation where I found it.

1. Wrong word that shifts the meaning

The AI picks a Telugu word that is close but not right, and the meaning changes.

Examples:
"Suspended" was written as సెలవు ప్రకటించడమైనది ("holiday declared"). The correct word is రద్దు. (2)
"Shifting work" was written with మార్పిడి ("exchange"). The natural word is తరలింపు. (3)
"Similar" was written as సమానమైన ("equal"). (9)
"Company president" was written with అధ్యక్షుడు, which sounds like a political post. (5)

Usual severity: Major, because the reader may still understand, but the word is clearly wrong.

2. Bookish or Sanskritized words in everyday contexts

The AI chooses formal written vocabulary where people speak plainly.

Examples:
కలుసుకుని instead of కలిసి in a chat between friends. (1)
ప్రదేశం instead of చోటు. (3)
సంపూర్ణ before a noun, where సంపూర్ణమైన is natural. (4)
దురదృష్టవశాత్తు in a shop message, where ప్రస్తుతానికి is enough. (9)
మరియు in a spoken greeting. (8)
వద్ద instead of దగ్గర. (9)
పట్టభద్రుడు instead of గ్రాడ్యుయేట్ in a news line. (5)

Usual severity: Minor, but one wrong word like సంపూర్ణ can be Major when a native reader notices it first.

3. Stiff passive forms

The AI uses -బడు passive verbs that sound like translated text.

Examples:
మార్చబడుతుంది for "will move". Better: మారుతుంది. (3)
తయారు చేయబడింది and కలపబడలేదు on a product label. Better: తయారు చేశారు and కలపలేదు. (4)

Usual severity: Minor.

4. Grammar and agreement errors

Examples:
మీ ఆర్డర్ చేసినందుకు uses "your" where "you" (మీరు) is needed. (9)
A masculine singular noun (పట్టభద్రుడైన వ్యక్తి) with a respectful plural verb (సంపాదిస్తున్నారు). (5)

Usual severity: Major, because these are errors a native speaker cannot read past.

5. Assumed gender

The source is gender-neutral, but the AI picks a masculine form.

Examples:
పట్టభద్రుడు for "graduate". (5)
వైద్యుడు for "a doctor". (7)

Usual severity: Major in the headline (it also broke agreement), Minor in the medicine instruction.

6. Added content

The AI adds things that are not in the source.

Examples:
A heading, a salutation and a sign-off added to two notices. (2, 3)
సురక్షితంగా ("safely") added. (2)
సరదాగా ("in a fun way") added. (6)
"Your family" became "all your family members", and "prosperous" was expanded to include happiness. (8)

Usual severity: Minor each time, but it appeared in six of ten evaluations, so it is a strong pattern.

6a. Tool extras

The tool also added labels, headings and an offer to make a greeting card, which are not part of any translation. I removed these from the AI output in every evaluation. (all, and 8 for the greeting card offer)

7. Repetition and stacked synonyms

Examples:
ఇబ్బంది and సంకోచం together. (6)
ఐశ్వర్యం and సమృద్ధి together. (8)
స్టాక్‌లో అందుబాటులో లేదు, which says "in stock" and "available" together. (9)
వస్తువు used three times in a short message. (9)

Usual severity: Minor.

8. Explaining instead of translating, and sentence shape

Examples:
The idiom "break the ice" was explained in a long sentence instead of rendered naturally. (6)
A headline was written as a full news sentence instead of a short noun phrase. (5)
One source sentence was split into two. (7, 10)
"Ages" was softened to చాలా రోజులు, losing the exaggeration. (1)

Usual severity: Minor.

What the AI did well

It did not translate the idiom word for word. (6)
It got the safety words in the medicine instruction right: సంప్రదించిన, తర్వాత మాత్రమే, మోతాదులోనే. (7)
Dates, times and money were correct, including మధ్యాహ్నం for 3:30 PM. (10)
The respect level (మీరు-style endings) was consistent where it mattered. (2, 9)
