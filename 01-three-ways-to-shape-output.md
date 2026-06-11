# Three ways to shape output

When a model's output falls short, the useful first question is which of three things is actually wrong, because each points to a different fix. Either the model was not told clearly enough what to do, or it lacked the specific information needed to answer, or it does not behave the right way by default no matter how it is asked. These three problems map to the three levers: prompting, retrieval, and fine-tuning. Naming the real problem first saves you from reaching for an expensive fix when a cheap one would do.

## Prompting changes the instructions

Prompting is changing what you tell the model: the task description, the examples, the format you want, the role it should take. It shapes output by improving the instructions the model is working from, without changing the model itself or what it has access to. This is the lever for when the model is capable and informed but is not doing what you want because the request was unclear, underspecified, or missing examples of the desired output. It is by far the cheapest and fastest to try, because it is just changing text, and it often resolves the problem on its own.

## RAG changes what the model knows right now

Retrieval-augmented generation, RAG, changes what information the model has in front of it at the moment it answers, by fetching relevant documents and including them in the prompt. It shapes output by grounding the model in specific, current, or private information it would not otherwise have, your own documents, recent data, facts beyond its training. This is the lever for when the problem is that the model does not know the particular thing being asked about, rather than that it cannot follow instructions or behave correctly. The model's abilities are unchanged; what changes is the material it reasons over for that request.

## Fine-tuning changes the default behavior

Fine-tuning changes the model itself, adjusting its weights by training it further on examples, so that its default behavior shifts. It shapes output by baking a pattern, a style, a format, a way of responding, into the model so it does that by default without being told each time. This is the lever for when the model needs to behave a certain way consistently and the behavior is hard to get reliably through instructions alone, or when you have many examples of the desired behavior and want the model to internalize them. It is the most involved and costly of the three, requiring data, training, and ongoing maintenance.

## They solve different problems

The reason to separate these clearly is that they are not interchangeable, and using the wrong one wastes effort. Fine-tuning will not teach the model a fact it needs for a specific question; that is a retrieval problem. Retrieval will not make a model follow a format it keeps ignoring; that may be a prompting or fine-tuning problem. Prompting will not give the model private data it has never seen; that is retrieval. Matching the lever to the actual problem, instructions, knowledge, or default behavior, is the whole point, and it is why the next pages treat each in turn before the final page covers how to choose and combine them.

## Try them cheapest first

A practical default follows from the cost difference: try prompting first, then retrieval, then fine-tuning, because each step up is markedly more expensive in effort, time, and ongoing maintenance, and the cheaper lever frequently solves the problem. Many cases that look like they need fine-tuning turn out to be a prompting fix or a retrieval fix once the real problem is named. Starting with the cheapest lever that could plausibly work, and only escalating when it genuinely falls short, avoids building and maintaining a fine-tuned model when a better prompt would have done. The order is not a rule for its own sake; it reflects that the levers rise steeply in cost while the cheap ones often suffice.
