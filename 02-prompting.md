# Prompting

Prompting is the cheapest and fastest way to change a model's output, and it goes further than people expect. Before reaching for retrieval or fine-tuning, it is almost always worth seeing how far a better prompt gets you, because changing text costs nothing but time and often resolves the problem outright. The art of prompting is being clear about the task, showing examples, and specifying the output, so the capable model in front of you actually does what you intend.

## Be clear and specific

The most common reason a model disappoints is that the request was vague, and the fix is to say precisely what you want. A specific task description, with the context the model needs and the constraints that matter, gives the model the information to produce the right output, where a terse or ambiguous request leaves it guessing. Spelling out the task, who the output is for, what to include and exclude, and any rules to follow turns a hit-or-miss request into a reliable one. Much of what looks like model weakness is underspecification, and clarity is the first and largest improvement available.

## Show examples

Showing the model a few examples of the input and the desired output, often called few-shot prompting, is one of the strongest prompting techniques, because it demonstrates the pattern rather than describing it. A model that is told the format and also shown two or three examples of it will follow the format far more reliably than one given the description alone. Examples are especially powerful for output shape, tone, and edge cases that are hard to specify in words. When a model keeps producing nearly-right output in the wrong form, adding good examples of the right form usually fixes it faster than more instructions.

## Specify the output

Telling the model exactly what the output should look like, the format, the structure, the length, whether it should be a list or prose or a particular data shape, removes a major source of disappointing results. A model left to choose its own format will often pick one you did not want; one told to respond in a specific structure will usually comply. For output that another system will consume, specifying a strict format and asking for nothing else is what makes the output usable. The clearer the target you describe, the closer the model lands to it, which is why output specification is a core part of a good prompt.

## Encourage reasoning where it helps

For tasks that require working through steps, asking the model to reason before answering, rather than jumping straight to a conclusion, often improves accuracy, because it gives the model room to work the problem rather than guessing. This helps most on tasks with multiple steps or where the answer depends on intermediate logic. It is not always needed, simple lookups do not benefit, and it costs more tokens, but for genuinely multi-step tasks, prompting the model to think through the problem before giving the final answer is a cheap accuracy gain available entirely through the prompt.

## Know prompting's limits

Prompting is powerful but bounded, and knowing where it stops is what tells you when to escalate. It cannot give the model information it does not have, your private documents, current facts beyond its training, the specific data a question turns on; that is a retrieval problem. And when a behavior must be perfectly consistent across enormous numbers of requests and resists every instruction and example you try, the prompt may have reached its limit and fine-tuning may be warranted. But these limits are reached less often than assumed. The discipline is to genuinely exhaust good prompting, clear instructions, strong examples, specified output, before concluding the problem needs the more expensive levers, because very often it does not.
