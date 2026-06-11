# Choosing and combining

The three levers are not a menu where you pick one; they address different problems and are often used together. The practical skill is diagnosing which problem you actually have, reaching for the cheapest lever that fits, and combining levers when a real system needs more than one. A common production setup uses all three: a fine-tuned or well-chosen model, prompted clearly, answering over retrieved information. Choosing well starts with naming the problem, not the solution.

## Diagnose the problem first

Before choosing a lever, identify what is actually wrong with the output. If the model is not following instructions or producing the right format, that is a prompting problem. If the model does not know the specific thing being asked, that is a knowledge problem for retrieval. If the model will not behave a certain way consistently no matter how it is asked, and you have examples of the right behavior, that is a candidate for fine-tuning. Many wrong choices come from skipping this step and reaching for a familiar or impressive-sounding lever. The diagnosis, instructions, knowledge, or default behavior, points to the lever, and getting the diagnosis right is most of getting the choice right.

## Reach for the cheapest fit

Once the problem is named, reach for the cheapest lever that addresses it, because the levers rise steeply in cost and the cheaper one often suffices. For an instructions problem, improve the prompt before anything else. For a knowledge problem, retrieval is the tool, and it is far cheaper than fine-tuning the knowledge in. Reserve fine-tuning for the behavior-consistency problem it is built for, and only after prompting has been genuinely tried. This is not about avoiding the powerful tools; it is about not paying for fine-tuning's data, training, and maintenance when a better prompt or a retrieval step would have solved the problem at a fraction of the cost.

## Combining the levers

Real systems frequently use more than one lever, because they have more than one of the underlying problems. A typical setup answers questions over private documents using retrieval, with a carefully written prompt that specifies how to use the retrieved material and what the output should look like, on a model that may be fine-tuned for the response style the application needs. Here retrieval supplies the knowledge, prompting supplies the instructions and format, and fine-tuning, if used, supplies the consistent behavior. They stack because they solve different parts of the problem. Combining them is normal, and the question for each lever is the same: does this part of the problem call for it.

## Retrieval and prompting together

The most common combination is retrieval plus prompting, and it covers a large share of real applications. Retrieval brings the right information into the context, and the prompt tells the model how to use it: answer only from the provided sources, cite where each claim came from, respond in a given format, say when the sources do not contain the answer. This pairing handles the knowledge problem and the instructions problem together, and it does so without the cost of fine-tuning. For many question-answering and assistant applications, a good retrieval system with a good prompt is the whole solution, and fine-tuning is never needed.

## Revisit as models change

The right choice is not fixed, because the models underneath keep improving, and a problem that needed an expensive lever on an older model may be solved by prompting alone on a newer one. Behaviors that once required fine-tuning are increasingly handled by capable general models with good prompts, and knowledge needs are well served by retrieval regardless of model. This means it is worth revisiting past decisions: a fine-tuned model built to solve a problem a year ago might be replaceable by a current general model and a better prompt, shedding the maintenance burden. The levers and their costs are stable, but where the line falls between them moves as models advance, so the cheapest-fit choice is worth re-checking over time rather than treated as settled.
