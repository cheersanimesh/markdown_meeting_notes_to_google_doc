# Markdown Meeting Notes to Google Doc Converter

## Brief Description

This project provides a Python tool that automatically converts markdown-formatted meeting notes into a professionally formatted Google Doc. The tool parses markdown syntax including headings, bullet lists, checkboxes, and paragraphs, and creates a new Google Doc with appropriate styling, formatting, and structure.

### Key Features

- **Automatic Formatting**: Converts markdown headings (H1, H2, H3) to styled Google Doc headings
- **Bullet Lists**: Supports both standard bullet points and checkbox-style action items
- **Smart Parsing**: Handles nested bullet points and special formatting
- **Action Item Highlighting**: Automatically highlights @mentions in checkbox lists
- **Footer Styling**: Formats footer content (meeting metadata) with italic, gray text, and right alignment
- **Automatic Permissions**: Sets documents to be readable by anyone with the link

### Supported Markdown Elements

- Headings (`#`, `##`, `###`)
- Paragraphs
- Bullet points (`-` or `*`)
- Checkbox lists (`- [ ]`)
- Nested bullet points (indentation-based)
- Horizontal rules (`---`) for footer separation

## Required Dependencies

Install the following Python packages:

```
google-api-python-client
google-auth
google-auth-httplib2
google-auth-oauthlib
```

## Setup Instructions

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd markdown_meeting_notes_to_google_doc
   ```

2. **Install Dependencies**

   The notebook includes a cell that installs all required dependencies. Alternatively, you can install them manually using pip:
   ```bash
   pip install google-api-python-client google-auth google-auth-httplib2 google-auth-oauthlib
   ```

3. **Google API Setup**

   - Ensure you have a Google account
   - The tool requires access to Google Docs and Google Drive APIs
   - When running in Colab, authentication is handled automatically through the OAuth flow

4. **Prepare Your Markdown**

   - The notebook includes a sample meeting notes template in the `MEETING_NOTES_MD` variable
   - You can modify this variable with your own markdown content
   - Alternatively, you can read markdown from a `.md` file

## How to Run in Colab

1. **Open the Notebook**
   - Upload `Animesh_Mishra_Assesment_Task.ipynb` to Google Colab
   - Or open it directly if stored in Google Drive

2. **Run the Setup Cell**
   - Execute the first cell to install required packages:
     ```python
     !pip install --quiet google-api-python-client google-auth google-auth-httplib2 google-auth-oauthlib
     ```

3. **Authenticate**
   - Run the cells containing the function definitions
   - When you execute `get_docs_service()` or `get_services()`, Colab will prompt you to authenticate
   - Click through the OAuth flow to grant access to Google Docs and Drive

4. **Execute the Main Function**
   - Run the cell that calls `create_doc_from_markdown(MEETING_NOTES_MD)`
   - The function will:
     - Create a new Google Doc
     - Parse the markdown content
     - Apply formatting and styling
     - Set document permissions
     - Print the document URL

5. **Access Your Document**
   - The notebook will output a URL to the created Google Doc
   - Click the URL or copy it to access your formatted document
   - The document is automatically set to "Anyone with the link can view"

### Example Usage

```python
# Using the default markdown content
doc_url = create_doc_from_markdown(MEETING_NOTES_MD)
print(doc_url)

# Using custom markdown and title
custom_markdown = """
# Team Meeting - January 2024
## Discussion Points
- Item 1
- Item 2
"""
doc_url = create_doc_from_markdown(custom_markdown, doc_title="Team Meeting - January 2024")
```

## Project Structure

```
markdown_meeting_notes_to_google_doc/
├── Animesh_Mishra_Assesment_Task.ipynb  # Main Jupyter notebook
└── README.md                             # This file
```

## Notes

- The tool is designed to work best in Google Colab for seamless authentication
- Documents created by this tool are automatically set to public read access
- The markdown parser supports a subset of markdown syntax optimized for meeting notes
- Action items with `@mentions` in checkbox lists are automatically styled in bold blue

## License

[Specify your license here]
