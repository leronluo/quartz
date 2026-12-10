---
dg-publish: true
---
source:
relations: [[-AI 人工智能]] [[-AI-llm]] 
type: [[=方]]


- ## general habbits
	- I recommend **clear cache(tokens)** when we start a new topic. the tokens in a context window are "expensive.
	- ==llm is giving '**pointers** that you can **reach further**.==
	- ==I use all of them as my "**llm council**, I refer to all of them.==
	- use tools to link to llm context.
	- use '**custom GPT** as a module to perform uniform/repetitive tasks. (==write 'instructions explicitly==)

- ## for information reference (out of box, without tool)
	- directly prompt a general knowledge (not spec. not recent) style question
	- use different apps as a 'concil to refer to
	- double check the primary source
	- use "**think** for 推理, like math, **problem solving**, coding
		- because there's a phase3 training called Reinforcement learning, to **train the model to learn** the best strategy to solve a problem.
		- it's fine to just use plain model for other/common cases

- ## tool: retrieve concrete documents
	- internet search (cool and useful)
		- the model can take all the searched content, and stuff them in the context window(memory), and then give your prompt the response.  
	    - when some 'emit triggers a "search internet trigger, then the model stops sampling token, but instead take the query the model gave to search the internet.
		- put all the webpages inside the token context window--the Chat's "working memory", this could be thousands of tokens. then Model refer back to your query, and reference the context window, and gives you the answer.
	- if you don't explicitly tell the model to search internet, it will sometimes do, and sometimes won't. the logic differ from different products.
	- so in my case, I would know that I need to turn on internet search as a tool, and instruct the Model to do this.  
```
Does Vercel offer a Postgresql database (latest)  
What is the Apple launch tomorrow? Are there any rumors on what it can be?  
What up with USAID?  
```
    


- ## file upload, concrete documents
	- the same logic to internet search. give the model something solid, to retrieve information for me.  
	- [[=猜 guess]]thinking: maybe in this case, a light weight model is enough, because the only purpose the Model serve is to act like a mediator--an user interfacefor me and the target text/content.
    - read paper together with llm    
		` can you give me a summary of this paper?    `
		` ask questions about spec. topic  `
		`we are reading the wealth of nations. please summarize this chapter to start.  `
    
- ## tool: python interpreter
	- instead of sampling parameters alone, the Model is now capable of writing a python program on the site, for you, to solve your question.
	- lager number cal.
	    `what is 23423*43534?  `
	    - some model do not automatically do this. --like Grok, Hallucinate the answer.
	- plot the data, visualization
        `Research OpenAI valuation (use search tool) over time and then **create a table** where for each year you enter their valuation.  `  
		` now fit a trendline and extrapolate until the year 2030. Mark the expected valuation in 2030.  `
	    - during this procedure, Model can still Hallucinate. so you should understand and keep an eye on the generated code by yourself.  
	- diagram generation
		-  can instruct Model to plot using a spec. render language, and copy-paste that into some renderer.  
    


- ## multi-modal: Direct Audio
	- voice type, and text to speech, uses sperate models, which do not count for multi-modal function inside a llm Model.
	- true multi-modal: instead of chunk text as tokens, we chunk little windows of sound into tokens. each has a frequency value. in this senario, there's no text tokens in the chat.  
	- OCR
		` Nutrition label for Byran...is as follows in the image. First, please **transcribe** it.  `
		` Group them and very briefly describe each of them, why they might be in the mix, and how evidence based they are. Rate each on the scale from 1-10 in how good the inclusion is. e.g. 10/10 would be a supplement that is very widely studied, evidence based, with very likely good effects, and very unlikely to be toxic.  `
    
    
- ## customization and make it a module
        all I'm doing is to saving myself some time. to create some Templates.  
    

- ```
  > I love learnin, explanations, education, insights. When you have an opportunity to be educational, or provide insight or a connection or an analogy, please take it.  
  ```
    
```
Background Information
    	  I am learning Korean, I'm beginner. 
    		  
    		  ### Instructions 
    		  I will give you a piece of text and I'd like you to extract the Korean vocabulary in those notes, adn print it out, one per line in the dictionary form. Next to each one, I'd like you to include the English translation as well.
    		  
    		  ### Example output
    		  
    		  ...
```
    