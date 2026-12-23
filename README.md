# Ask My Notes

I had a 57-page electrical machines study guide and wanted to ask it questions
instead of scrolling through it. This notebook takes a PDF, finds the parts
related to a question, and gets a small language model to answer from those
parts only. It also shows which pages it used.

## How it works

1. Reads the PDF page by page and cuts it into 120-word pieces (171 for my file).
2. Finds the 4 pieces closest in meaning to the question, using MiniLM
   embeddings.
3. Gives them to Qwen2.5-1.5B, which is told to say "I don't know" if the answer
   isn't there.

There is also a plain word-matching search (TF-IDF) to compare against.

## Problems so far

- It can't read scanned or handwritten notes. My control systems notes came out
  as 0 words.
- Formulas get mangled when text is pulled out of the PDF, so I only ask about
  concepts, not numericals.

## Still to do

Test it on 30 questions, including 5 the notes don't answer.

## Running it

Open it in Colab, switch to a T4 GPU, run the cells and upload a typed PDF.
