# Fine-tuning

Fine-tuning changes the model itself, training it further on examples so that a desired behavior becomes its default. It is the most involved of the three levers, requiring training data, the training process, and ongoing maintenance, and it is the right tool for a narrower set of problems than people often assume. Fine-tuning shapes how the model behaves by default; it does not reliably teach the model facts, which is a retrieval problem. Knowing what fine-tuning is genuinely good at keeps it from being reached for prematurely.

## What fine-tuning does

Fine-tuning adjusts the model's internal weights by training it on a set of example inputs and desired outputs, so that the patterns in those examples become part of how the model responds by default. After fine-tuning, the model tends to produce the trained behavior without being instructed each time, because the behavior is now built in rather than requested through the prompt. This is the defining feature: where prompting asks for a behavior every request and retrieval supplies facts every request, fine-tuning changes the model so the behavior is its baseline. The change persists across all requests to that model without needing to be specified.

## What it is good for

Fine-tuning is well suited to instilling a consistent behavior, style, or format that is hard to get reliably through prompting, especially when you have many examples of the desired output. If a model needs to respond in a very specific style or structure across enormous volumes of requests, and prompting gets it mostly right but not reliably enough, fine-tuning on many examples of the correct output can make that behavior dependable. It can also make a model handle a specialized kind of task more consistently when you can show it many examples. The common thread is a behavior or pattern, demonstrated by plentiful examples, that you want to become the default.

## What it is not good for

Fine-tuning is a poor tool for giving a model knowledge, which is the most common way it is misapplied. Training facts into a model does not make them reliably retrievable or current, the model may not recall them accurately, cannot cite them, and holds whatever it was trained on until retrained, so the facts go stale. When the problem is that the model needs specific or current information, retrieval is the right lever, not fine-tuning. Reaching for fine-tuning to teach facts usually produces a model that is expensive to maintain and still wrong on the details, when a retrieval system would have answered accurately and stayed current. Fine-tuning changes behavior, not knowledge.

## The real costs

Fine-tuning carries costs that prompting and retrieval do not, which is why it sits last in the try-cheapest-first order. It requires a quality dataset of examples, which takes effort to assemble and clean. It requires the training itself. And it creates an ongoing burden: the fine-tuned model is a thing you now maintain, that may need retraining as needs change or as base models improve, and that can lag behind newer general models. These costs are worth paying when fine-tuning genuinely solves a problem the cheaper levers cannot, but they are real and recurring, and they are easy to underestimate when fine-tuning is chosen before prompting and retrieval have been given a fair try.

## When fine-tuning earns its place

Fine-tuning is the right choice when a specific behavior, style, or format must be consistent across many requests, prompting has been genuinely exhausted and still falls short of the reliability needed, and you have or can build a good set of examples demonstrating the desired output. In that situation the cost of fine-tuning buys something the cheaper levers could not deliver. Outside it, the better move is usually a stronger prompt or a retrieval system. The test is whether the problem is one of default behavior that resists instruction, with examples to learn from, rather than one of unclear instructions or missing knowledge. Reached for the behavior-consistency problem it is built for, after the cheaper levers have been tried, fine-tuning earns its place; reached for first, or for a knowledge problem, it rarely does.
