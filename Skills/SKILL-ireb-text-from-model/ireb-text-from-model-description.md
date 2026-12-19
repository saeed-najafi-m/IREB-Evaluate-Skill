# Generate Text from Model

Skill: [ireb-text-from-model](ireb-text-from-model/SKILL.md)

---

### RE Task Description

Models in UML, BPMN, or SysML v2 describe a system precisely, but many stakeholders cannot read them. To validate a model, these stakeholders need its content in natural language: what the main elements are, how they relate, and which requirements the model expresses. Writing this explanation by hand requires modeling expertise and is time-consuming, and requirements hidden in the notation are easily overlooked.

### AI Approach

An AI-based approach supports model-to-text generation by reading a model, given as a diagram image or in a machine-readable or textual notation such as XMI, PlantUML, BPMN 2.0 XML, or SysML v2 textual notation, and explaining it in plain language for the given audience. It first lists the model elements and their relations with a short explanation of each, then describes how they work together, e.g. as a walk-through of a process or a state machine. Finally, it states the requirements the model expresses in natural language, classified as functional requirements, quality requirements, or constraints, each referencing the model elements it is based on. Requirements that rely on rules of the modeling language rather than on what the model shows are marked as interpreted, and unclear or missing parts of the model are listed as open points.

### Conclusion

Applied to model validation, the approach makes models accessible to stakeholders without modeling knowledge and makes the requirements in a model explicit and traceable. Expert review is required to ensure that the text reflects the model correctly; check interpreted statements against the model and validate open points with the model author and stakeholders.

### Pitfalls & Tips

Read on for some useful tips on how to use GenAI appropriately, and avoid the following pitfalls.

> **Semantic loss during model-to-text translation**
>
> **Risk:** When converting models to text, details such as multiplicities, guards, or triggers are dropped or softened. Low-quality input (e.g. screenshots or PDFs without machine-readable metadata) amplifies this effect.
>
> **Mitigation:** Prefer machine-readable model formats (e.g. XMI). Validate outputs against the source model.

> **Loss of visual context elements in translation**
>
> **Risk:** Visual elements such as colours, icons, or stereotypes in diagrams carry semantic meaning that is flattened or omitted when converted to text.
>
> **Mitigation:** Describe visually encoded meanings as text in the prompt before conversion. Manually review the translated text for missing context elements.

For **general pitfalls** that apply across all tasks, also see: General Pitfalls

### API Usage

For an API call, treat the prompt above as system prompt and use the separate user prompt below instead of the `## Input` section of the system prompt:

```
## Input

The model to explain is provided below between <DOCUMENTS> tags, in textual notation or as attached images.

<DOCUMENTS>
{{input_documents}}
</DOCUMENTS>

The modeling language and diagram type, if any, are provided below between <DIAGRAM_TYPE> tags.

<DIAGRAM_TYPE>
{{diagram_type}}
</DIAGRAM_TYPE>

The audience of the explanation, if any, is provided below between <AUDIENCE> tags.

<AUDIENCE>
{{audience}}
</AUDIENCE>

The context of the model, if any, is provided below between <CONTEXT> tags.

<CONTEXT>
{{context}}
</CONTEXT>

The legend for colors and other markings, if any, is provided below between <LEGEND> tags.

<LEGEND>
{{legend}}
</LEGEND>

Do not ask questions. Where the instructions say to ask, decide yourself and record the decision under Assumptions and Limitations. Return only the Markdown document.
```

If the model is a diagram image, send the image as an image input in the same user message and leave `{{input_documents}}` empty or name the image there.
