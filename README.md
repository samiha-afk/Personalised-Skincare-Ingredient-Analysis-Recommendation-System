# Personalised Skincare Ingredient Analysis System

**First Draft | In Progress**

## Overview

An ingredient-based skincare analysis system designed to help users make more informed product choices based on their individual skin profiles.

The system analyses skincare product ingredients against a structured ingredient database to identify potential benefits, skin-type compatibility, declared allergens, caution ingredients, and un-recognised components.

The goal is to make complex skincare ingredient information easier to understand through data-driven analysis.

## Current Features

- **Product Search:** Search for skincare products using product names and brands.
- **Ingredient Retrieval:** Retrieve available ingredient information through Open Beauty Facts API.
- **Ingredient Analysis:** Examine individual ingredients using a structured database.
- **Skin Profile Matching:** Compare ingredient metadata with selected skin types and concerns.
- **Allergy Detection:** Flag ingredients matching allergies declared by the user.
- **Caution Identification:** Highlight ingredients that require additional attention.
- **Unknown Ingredient Detection:** Identify ingredients not yet covered by the database.
- **Explainable Results:** Display ingredient-level explanations and an overall product assessment.

## Technologies Used

| Technology | Purpose |
| Python | Core programming language |
| Pandas | Data handling and analysis |
| Jupyter Notebook | Development environment |
| Requests | API communication |
| Open Beauty Facts API | Skincare product and ingredient retrieval |

## How It Works

1. The user enters their skin type, skin concerns, sensitivities and declared allergies.
2. The user searches for a skincare product by name and brand.
3. The system retrieves available product information.
4. If automatic retrieval is unavailable, the user can manually enter the ingredient list.
5. Ingredients are separated and checked against the ingredient database.
6. The system evaluates ingredient information against the user's profile.
7. An ingredient report and overall assessment are displayed.

## Data Sources

- [Open Beauty Facts](https://world.openbeautyfacts.org/)
- [Skincare Ingredients Dataset](https://github.com/bsyilmaz/skincare-ingredients-dataset)

These sources support product retrieval and ingredient information. The project also uses a custom ingredient database and matching rules.

## Current Development Stage

This is the first draft of the project.

Current development priorities include:

- Expanding ingredient database coverage.
- Improving ingredient recognition and alias matching.
- Improving product ingredient-list parsing.
- Refining skin-profile matching.
- Improving recommendation logic.
- Developing a more user-friendly interface.

## Limitations

- Product information depends on the availability and accuracy of external database records.
- Not every cosmetic ingredient is currently recognised.
- Ingredient matching does not establish clinical effectiveness or guarantee product safety.
- Allergy detection relies on matching declared ingredients and known aliases.
- Results are informational and are not a substitute for professional dermatological advice.

## Project Objective

To explore how structured data, ingredient databases and rule-based analysis can help users understand skincare formulations and make more informed product choices.

**Status:** In Progress — First Draft
