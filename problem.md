- Testing agent mem paper categories and connections, to see how good they are
- if passed move forward w code and prompting
- This is important as we can know how clearly it identifies the categories.
- we can use categories for rooms and adding them to right rooms/projects based on that.
- we can use Ω task to figure out which tasks belong to a project or notion

- extremely quick in finding connections as everything is local.

## what we are missing in the annotations

- full text which user types and reads on the web, as well as in the chat to scrape and add it to the memory block which we save.
- currently only overview is saved which makes it basic memory we will need that for better memory timeline, and logging w mind mirror.
- OCR is limited and constrained due to output token

## Agentic Video Analysis Thoughts
- it does excellent text extraction w ocr.
- it knows user is using which file and corresponds w user tasks, it saves to the rooms memory.
- gemini 2.0 flash is extremely good when asked to  focus on certain part of the video which we need info on.
- I tried ocr text + user actions it fails due to output token length, possible using better ocr engine in tool to do that and add that. ocr would be too much unstructured data.
- better way to do this by using user action w code changes, or user actions in the recording.
##### Potential Solutions to improve video analysis
- Adding more context to video analysis like person's name,  memory like previous logs, and actions user did.
Context export problem
- we use multiple ai apps and llms. there is no easy way to export context among them and store memories, which can be done using mirror note.
##### Mirror Notes + memories
- we can take context from mirror notes, and then create memories based on that, how the implementation is going on or how the task is done, 
- how to get maximum context from the screenpipe integration.







```mermaid
graph TD
    A[Working Memory<br/>200K Tokens] --> B[Compact Summary<br/>20K Tokens]
    A --> C[Working Token Space<br/>100K Tokens]
    A --> D[Prompt<br/>1K Tokens]
    A --> E[User Details + Summary<br/>10K Tokens]
    A --> F[Reserved/Other<br/>69K Tokens]
    
    style A fill:#e1f5fe,color:#000000
    style B fill:#fff3e0,color:#000000
    style C fill:#f3e5f5,color:#000000
    style D fill:#e8f5e8,color:#000000
    style E fill:#fce4ec,color:#000000
    style F fill:#f5f5f5,color:#000000
    
```