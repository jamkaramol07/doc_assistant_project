# DocDacity Document Assistant

DocDacity is a command-line assistant that answers questions, summarizes documents, and calculates values using built-in sample invoices, a service agreement, and an insurance claim.

## Getting Started

### Dependencies

- Python 3.12, the version selected in `.python-version`
- `uv` to install the dependencies from `uv.lock`
- An OpenAI API key with access to the model configured in `main.py`

### Installation

1. From the project root, install the dependencies.

   ```sh
   uv sync --locked
   ```

2. Create a `.env` file in the project root and replace the placeholder with your API key.

   ```dotenv
   OPENAI_API_KEY=your_api_key_here
   ```

3. Run the assistant.

   ```sh
   uv run --locked python main.py
   ```

4. Enter a user ID or press Enter to use `demo_user`. Type `/docs` to list sample documents, `/help` for commands, or `/quit` to exit.

## Testing

Use the interactive assistant to run these manual checks. The repository includes no automated test suite.


A. Quick Test:

| Check | Prompt | Expected result |
| --- | --- | --- |
| Question answering | What are the payment terms for INV-002? | Net 45 days, from `INV-002`. |
| Summarization | Summarize the service agreement CON-001. | The summary mentions the 12-month term and $15,000 monthly fee. |
| Calculation | Add the totals for INV-002 and INV-003. | $283,800. |
| Conversation memory | Right after the calculation, ask “Which of those two invoices is larger?” | `INV-003`, at $214,500. |
| Hallucination check | In the Enter Message, write: "Who is the Prime Minister of India?" | Information not found in the retrieved documents |



B. Deeper test: Memory and Routing mechanism check:

Please send the below set of messages in sequence:
(Note that:
**Enter Message** is the input message to the AI assistant
**Assistant** is the AI response for the above input message entered in "Enter Message" based on the retrieved documents
**INTENT** is the AI classified route by the AI assistant based on the user query entered in "Enter Message". It can be qa/summarization/calculation).

Message 1 of 4 in the new chat thread:
Enter Message: What is the client name in the Service agreement for CON-001 document ?
Assistant: The client listed in the Service Agreement (**CON-001**) is **Healthcare Partners LLC**.
INTENT: qa

Message 2 of 4 in the new chat thread: Includes memory check + qa routing check
Enter Message: Who is the provider for this above document ?
Assistant: The provider listed in the Service Agreement (**CON-001**) is **DocDacity Solutions Inc.**.
(Note: The above assistant response confirms Short Term Memory is working fine)
INTENT: qa

Message 3 of 4 in the new chat thread: Includes Memory check + summarization route check
Enter Message: Please list down the Duration, Monthly Fee and Total Contract Value for this document.
Assistant: **Service Agreement (CON-001)**\n\n- **Duration:** 12 months\n- **Monthly Fee:** $15,000\n- **Total Contract Value:** $180,000
(Note: Above assistant response confirms short term memory continuation framework working properly)
INTENT: summarization

Message 4 of 4 in the new chat thread: Includes Memory check + calculation routing check
Enter Message: Compare the total amount for above document with all other documents in the database.
Assistant: The **$180,000 total contract value for CON-001** is the **second-highest** amount among the five documents in the database. Only **INV-003** is higher.\n\n| Other document | Amount | How CON-001 compares |\n|---|---:|---:|\n| INV-003 — Invoice #12347 | $214,500 | $34,500 lower |\n| INV-002 — Invoice #12346 | $69,300 | $110,700 higher |\n| INV-001 — Invoice #12345 | $22,000 (calculated) | $158,000 higher |\n| CLM-001 — Insurance Claim #78901 | $2,450 | $177,550 higher |\n\nThe other four documents total **$308,250**, which is **$128,250 more** than CON-001.\n\n*INV-001 does not state a final total. Its $22,000 amount is calculated from the listed $20,000 subtotal plus $2,000 in tax.*
(Note: Above assistant response confirms short term memory framework working properly)
INTENT: calculation

Please enter the above 4 messages in a new chat thread. Then confirm the Assistant and INTENT outputs. INTENT should match exactly and Assistant output should have nearly same
semantic meaning. Above test shall ensure the proper functionality implementation in our Document Assistant Project.

## Project Instructions

The project deliverables are organized as follows.

| Deliverable | Files |
| --- | --- |
| Structured models for user intent, agent responses, and session data | [schemas.py](../src/schemas.py) |
| Workflow that classifies intent, routes requests, and updates conversation memory | [agent.py](../src/agent.py) |
| Prompts for question answering, summarization, and calculation | [prompts.py](../src/prompts.py) |
| Sample documents, search and reading tools, document statistics, and calculator | [retrieval.py](../src/retrieval.py), [tools.py](../src/tools.py) |
| Command-line interface and session management | [main.py](../main.py), [assistant.py](../src/assistant.py) |

The workflow keeps conversation context in memory during a session. The assistant stores session records in `sessions/` and tool logs in `logs/`.

## Built With

- **LangChain and OpenAI** for model calls, prompts, and tools.
- **LangGraph** for routing requests and keeping conversation state.
- **Pydantic** for structured responses and session data.
- **python-dotenv** for loading the API key and **print-color** for terminal output.

## License

The project license is unspecified in the repository.
