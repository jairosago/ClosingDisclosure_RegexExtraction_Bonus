# Closing Disclosure Regex Extraction Bonus

## Overview
This project is a UiPath automation created as a bonus exercise to demonstrate the use of regular expressions for extracting structured data from PDF documents.

The automation focuses on extracting tabular data from **Section B (Services Borrower Did Not Shop For)** of a Closing Disclosure PDF.

## Process Description
The automation performs the following steps:
- Reads the Closing Disclosure PDF document
- Extracts the full text from the PDF
- Uses regular expressions to identify and isolate Section B
- Parses the extracted section to obtain structured tabular data
- Displays the extracted data for validation purposes

## Key Concepts Demonstrated
- Regular Expressions (Regex)
- PDF text extraction
- Structured data parsing
- UiPath workflow modularization

## Project Structure
- **Main.xaml**: Entry point of the automation
- **Utils/**: Contains reusable workflows for regex-based extraction
- **Data/**: Supporting files (no sample PDFs included)

## Notes
- Sample PDF documents are not included in the repository for security and best practices reasons.
- This project is intended to demonstrate regex-based extraction logic rather than full end-to-end automation.
