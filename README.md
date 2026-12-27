AI PowerPoint Generator

Project Overview

The AI PowerPoint Generator is an AI-powered application that automatically creates professional PowerPoint presentations from user-provided topics. It uses Google Gemini AI to generate structured content, slide titles, and concise bullet points, and converts them into downloadable PowerPoint presentations.

Features

- Generate presentation content from a user-provided topic.
- Automatically generate slide titles and bullet points using AI.
- Select the number of slides.
- Choose from multiple presentation themes.
- Organize content into logical sections.
- Automatically create title and conclusion slides.
- Export presentations as downloadable ".pptx" files.

Technologies Used

Technology| Purpose
Python| Main programming language
Google Colab| Development and execution environment
Google Gemini API| AI-based content generation
Gemini 3.5 Flash Lite| Generates presentation content
python-pptx| Creates and formats PowerPoint slides
ipywidgets| Builds the interactive user interface
JSON| Structures AI-generated presentation content

System Workflow

1. User Input: The user enters a presentation topic, slide count, audience, and design preference.
2. AI Content Generation: Gemini AI generates presentation titles, sections, and bullet points.
3. Content Organization: Generated information is arranged into a logical slide structure.
4. PowerPoint Creation: Python-pptx creates and formats the presentation.
5. Download: The completed PowerPoint file is generated in ".pptx" format.

Installation and Requirements

Install the required Python libraries:

pip install google-genai python-pptx ipywidgets

How to Run

1. Open the project notebook in Google Colab.
2. Install the required dependencies.
3. Obtain a Gemini API key from "Google AI Studio" (https://aistudio.google.com/apikey).
4. Run the notebook.
5. Enter your Gemini API key.
6. Provide a presentation topic.
7. Select the number of slides, audience, and design theme.
8. Click Generate PowerPoint.
9. Download the generated ".pptx" presentation.

Available Design Themes

- Professional
- Modern
- Minimal
- Academic

Output

The application generates a complete PowerPoint presentation containing:

- A title slide
- AI-generated content slides
- A thank-you slide

The final presentation is available as a downloadable Microsoft PowerPoint (".pptx") file.

Applications

- Academic presentations
- Educational projects
- Business presentations
- Technical presentations
- Seminar and project presentations

Future Enhancements

- AI-generated images for slides.
- Automatic chart and diagram generation.
- More customizable presentation templates.
- Slide preview and editing functionality.
- Export options in PDF format.
