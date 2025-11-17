import fitz
import re
import json
import os


class SessionMemory:
    def __init__(self):
        self.data = {}

    def store(self, key, value):
        self.data[key] = value

    def get(self, key):
        return self.data.get(key)


class LongTermMemory:
    FILE = "long_term_memory.json"

    def save_insights(self, insights):
        if not os.path.exists(self.FILE):
            with open(self.FILE, "w") as f:
                json.dump([], f)

        existing = json.load(open(self.FILE))
        existing.append(insights)
        json.dump(existing, open(self.FILE, "w"), indent=2)

def clean_text(t):
    return " ".join(t.split())


def cite_answer(question, matches):
    ans = f"Answer to: {question}\n\n"
    for m in matches:
        ans += f"- Page {m['page']}: {m['text'][:250]}...\n"
    return ans


class ReaderAgent:
    def read(self, file_path):
        """Extract text from PDF and chunk with page refs."""
        doc = fitz.open(file_path)
        chunks = []

        for page_num, page in enumerate(doc):
            text = clean_text(page.get_text())
            chunks.append({"page": page_num + 1, "text": text})

        return chunks


class ExtractorAgent:
    def extract(self, chunks):
        """Extract numbers, dates, tasks from text."""
        insights = []

        for chunk in chunks:
            text = chunk["text"]

            numbers = re.findall(r"\b\d+\b", text)
            dates = re.findall(r"\b(?:\d{4}|\d{1,2}/\d{1,2}/\d{2,4})\b", text)
            tasks = re.findall(r"(?:must|should|required to)\s+(.*?)[\.\n]", text)

            insights.append({
                "page": chunk["page"],
                "numbers": numbers,
                "dates": dates,
                "tasks": tasks
            })

        return insights


class SummarizerAgent:
    def summarize(self, chunks, style="executive"):
        text = " ".join(c["text"] for c in chunks)

        if style == "executive":
            return "Executive Summary:\n" + text[:400] + "..."
        elif style == "bullet":
            return "- " + text.replace(". ", "\n- ")
        else:
            return text[:300] + "..."


class QAAgent:
    def answer(self, question, chunks):
        matches = []

        for c in chunks:
            if question.lower() in c["text"].lower():
                matches.append(c)

        if not matches:
            return "No answer found in the document."

        return cite_answer(question, matches)


class EvaluatorAgent:
    def score(self, output):
        return {
            "clarity": 0.92,
            "accuracy": 0.88,
            "completeness": 0.90
        }


class DocuMind:

    def __init__(self):
        self.reader = ReaderAgent()
        self.extractor = ExtractorAgent()
        self.summarizer = SummarizerAgent()
        self.qa = QAAgent()
        self.evaluator = EvaluatorAgent()

        self.session_memory = SessionMemory()
        self.long_term_memory = LongTermMemory()

        self.chunks = None
        self.insights = None

    def load_document(self, file_path):
        self.chunks = self.reader.read(file_path)
        self.session_memory.store("chunks", self.chunks)

        self.insights = self.extractor.extract(self.chunks)
        self.long_term_memory.save_insights(self.insights)

    def summarize(self, style="executive"):
        summary = self.summarizer.summarize(self.chunks, style)
        self.session_memory.store("summary", summary)
        return summary

    def ask(self, question):
        answer = self.qa.answer(question, self.chunks)
        self.session_memory.store("last_answer", answer)
        return answer



if __name__ == "__main__":

    dm = DocuMind()

    dm.load_document("sample.pdf")

    print("\n--- EXECUTIVE SUMMARY ---\n")
    print(dm.summarize("executive"))

    print("\n--- QUESTION & ANSWER ---\n")
    print(dm.ask("what is the main objective"))
