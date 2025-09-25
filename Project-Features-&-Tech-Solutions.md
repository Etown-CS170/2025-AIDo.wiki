## Project Description
AI-Do is a wedding planning assistant that aims to reduce stress during the engagement period. Through the use of a 24/7 chatbot, budgeting system, calendar, and creative assistant, AI-Do helps couples prepare effectively and efficiently in terms of time and money. The chatbot will involve a simple message system. The smart budget will use graphing tools to display and modify budget plans. The calendar will help display deadlines of when things need to be completed to stay on track. The creative assistant will operate similarly to the chatbot.

## Feature Requirements
1. AI Chatbot
2. Smart Budget
3. Calendar
4. Image Generation (Creative Assistant)

## Technologies
### General Tech Stack
* React
* NodeJS
* TypeScript

**Reasoning:** Will require a learning curve, but should compliment my learning for Capstone. Plus I should be able to do everything I need to do within these technologies. Additionally, there are react chart libraries which could be useful for getting a pie chart in for the budget.

#### Alternative Options
* PHP
* JavaScript
* Python (Flask)

**Note:** More comfortable picks. Would be very similar to work over the summer.

### AI Chatbot
* OpenAI
* LangChain

**Reasoning:** I have experience with these. They seem to work really well. Doesn't really seem like anything needs to be changed, but I might experiment with other models if I have the time.

#### Alternative Options
* Claude Sonnet
* Gemini
* Copilot

### Smart Budget & Calendar
* React Bootstrap
* Recharts (for pie charts)

**Reasoning:** Would allow easy creation of a calendar and budgeting tool. Will have to experiment with various calendars and budget tools, but I have already seen a few calendars and pie charts that I like. Bootstrap has datepicker/calendar components built in making it superior to other options.

#### Alternative Options
* TailwindCSS
* Bulma

### Image Generation (Creative Assistant)
* OpenAI

**Reasoning:** I tested a few hugging face models that were supposedly specifically designed for wedding image generation. They all took a very long time to run so it might be better to go with OpenAI for the speed aspect. Plus the OpenAI generated images look very good compared to the hugging face models I got to run.

#### Alternative Options
Hugging Face Models:
* [pre-wedding](https://huggingface.co/gunadnyaraut/pre-wedding?text=Generate+a+wedding+invitation+that+combines+a+gold+and+white+color+scheme+with+a+purple+and+white+one)
* [weddingtable](https://huggingface.co/gbsalinetti/weddingtable)
* [wedding-decor-ai](https://huggingface.co/stablediffusionapi/wedding-decor-ai)
