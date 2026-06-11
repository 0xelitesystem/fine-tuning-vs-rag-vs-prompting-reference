# RAG

Retrieval-augmented generation, RAG, is the lever for when the problem is that the model does not know the specific thing being asked about. Instead of relying on what the model learned in training, RAG fetches relevant information at request time and puts it in the prompt, so the model answers from material it can see rather than from memory. This is how you get a model to answer accurately about your own documents, current information, or any facts beyond its training, without changing the model itself.

## What RAG does

RAG works by retrieving documents or passages relevant to the question and including them in the prompt, so the model reads them and answers grounded in that material. The model's abilities are unchanged; what changes is that it now has the specific, relevant information in front of it for this request. This solves the knowledge problem directly: a model that knew nothing about your internal documentation can answer questions about it accurately if the relevant section is retrieved and supplied. The model is doing what it always does, reading and reasoning over the text in its context, but the text now includes the facts the question depends on.

## Why retrieval rather than training the facts in

It might seem simpler to train the facts into the model through fine-tuning, but retrieval is usually the better tool for knowledge, for several reasons. Information changes, and a retrieval system can fetch the current version while a fine-tuned model holds whatever it was trained on until retrained. The body of knowledge is often large and specific, and retrieving the relevant piece per question is more practical than training all of it in. And retrieval can cite its sources, showing which document an answer came from, which fine-tuning cannot. For knowledge that is current, large, private, or that needs to be traceable, retrieval fits where fine-tuning does not.

## Grounding and citations

A major benefit of RAG is grounding: because the model answers from supplied source material, the answer can be tied back to that material, and the model can cite where each claim came from. This makes answers checkable, a user or system can verify the claim against the cited source, and it reduces the model inventing facts, since it is answering from provided text rather than from memory. Grounding is why RAG is favored for applications where accuracy and traceability matter, such as answering from a documentation set or a knowledge base. The retrieved sources are both the model's information and the evidence for its answer.

## RAG depends on good retrieval

The quality of a RAG system rests on retrieving the right material, because the model can only answer from what it is given. If retrieval fetches irrelevant or incomplete passages, the model answers from poor material and the output suffers, regardless of how capable the model is. This means the retrieval step, how documents are split, indexed, and matched to the question, largely determines the system's quality. A RAG system that returns the wrong passages will give wrong or unhelpful answers even with a strong model. Getting retrieval right, so the relevant material reliably reaches the model, is the core engineering work of RAG and where most of its quality is won or lost.

## When RAG is the right lever

RAG is the right choice when the problem is knowledge rather than instructions or behavior: the model needs specific, current, private, or large bodies of information it does not have, and the answers should be grounded and ideally traceable. It is the standard approach for question answering over your own content, for keeping answers current as information changes, and for any case where you need to know which source an answer came from. It is not the fix for a model that ignores your format or will not adopt a behavior; those are prompting or fine-tuning problems. Reached for the knowledge problem it is built for, RAG is often the lever that turns a model that cannot answer your specific questions into one that answers them accurately and with sources.
