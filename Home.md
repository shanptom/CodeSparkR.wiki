# CodeSparkR Usage Demo and Examples

## Overview
CodeSparkR provides seamless AI assistance directly in your R workflow. This demo covers setup, basic usage, and advanced scenarios with practical examples.

## Setup

### 1. Installation
```r
# Install from GitHub
devtools::install_github("shanptom/codesparkr")

# Load the package
library(codesparkr)
```

### 2. API Key Configuration
```r
# Method 1: Using .Renviron (recommended)
usethis::edit_r_environ()
# Add: OPENROUTER_API_KEY="your_key_here"
# Restart R session

# Method 2: Set for current session only
Sys.setenv(OPENROUTER_API_KEY = "your_actual_key_here")
```

## Basic Usage Examples

### Example 1: Simple Code Generation
```r
# Ask for help with a basic data manipulation task
result <- ask_ai(
  prompt = "Create R code to calculate summary statistics for the mtcars dataset",
  model = "google/gemini-2.0-pro"
)
```

**Expected output**: Clean R code for calculating mean, median, standard deviation, etc. for mtcars.

### Example 2: Code Explanation
```r
# Get explanation of complex code
ask_ai(
  prompt = "Explain what this R code does step by step: 
           mtcars %>% 
           group_by(cyl) %>% 
           summarise(avg_mpg = mean(mpg), .groups = 'drop')",
  model = "anthropic/claude-3-sonnet"
)
```

### Example 3: Bug Fixing
```r
# Get help fixing problematic code
ask_ai(
  prompt = "Fix this R code that's giving an error:
           data <- read.csv('file.csv')
           result <- data %>% filter(column_name = 'value')",
  model = "openai/gpt-4"
)
```

## Advanced Usage with Context Files

### Example 4: Analyzing Multiple Scripts
```r
# Create sample files for demonstration
write(
  "# Data loading script
library(dplyr)
data <- read.csv('sales_data.csv')
cleaned_data <- data %>% filter(!is.na(amount))",
  file = "load_data.R"
)

write(
  "# Analysis script  
library(ggplot2)
summary_stats <- cleaned_data %>% 
  group_by(region) %>% 
  summarise(total_sales = sum(amount))",
  file = "analyze_data.R"
)

# Ask AI to analyze both scripts
ask_ai(
  prompt = "Compare these two R scripts and suggest improvements for code organization and efficiency",
  model = "google/gemini-2.0-pro",
  context_files = c("load_data.R", "analyze_data.R")
)
```

### Example 5: Data Documentation Review
```r
# Create a sample dataset description
write(
  "Dataset: Customer Purchase History
Variables:
- customer_id: Unique identifier
- purchase_date: Date of purchase
- amount: Purchase amount in USD
- category: Product category
- region: Geographic region",
  file = "data_description.txt"
)

# Ask for analysis suggestions
ask_ai(
  prompt = "Based on this dataset description, suggest a comprehensive exploratory data analysis workflow in R",
  model = "anthropic/claude-3-opus",
  context_files = "data_description.txt",
  save_to_file = TRUE,
  filename = "eda_workflow.Rmd"
)
```

## Working with Different Output Formats

### Example 6: Saving to File for Later Use
```r
# Generate code and save as .Rmd file
ask_ai(
  prompt = "Create a complete R script for time series analysis of monthly sales data",
  model = "google/gemini-2.0-pro",
  save_to_file = TRUE,
  filename = "time_series_analysis.Rmd",
  open_file = TRUE  # Opens in RStudio automatically
)
```

### Example 7: Getting Raw Output for Custom Processing
```r
# Get raw response for custom handling
raw_response <- ask_ai(
  prompt = "Generate R code for creating an interactive dashboard with shiny",
  model = "openai/gpt-4",
  format_output = FALSE,
  return_cleaned = FALSE
)

# Process the raw response as needed
processed_code <- stringr::str_extract_all(raw_response, "```r\\n(.*?)\\n```")
```

## Model Selection Examples

### Example 8: Using Different Models for Different Tasks
```r
# Use a fast model for quick questions
quick_help <- ask_ai(
  prompt = "What's the difference between lapply and sapply?",
  model = "meta-llama/llama-3.1-8b-instruct:free"  # Free model
)

# Use a premium model for complex analysis
complex_analysis <- ask_ai(
  prompt = "Design a machine learning pipeline for customer churn prediction",
  model = "anthropic/claude-3-opus",  # Premium model
  save_to_file = TRUE
)
```

## Real-World Scenarios

### Example 9: Code Review and Optimization
```r
# Create a sample analysis script
write(
  "# Inefficient code example
library(dplyr)
data <- read.csv('large_dataset.csv')
for(i in 1:nrow(data)) {
  if(data$category[i] == 'A') {
    data$processed[i] <- data$value[i] * 1.1
  } else {
    data$processed[i] <- data$value[i] * 0.9
  }
}
write.csv(data, 'processed_data.csv')",
  file = "inefficient_code.R"
)

# Ask for optimization suggestions
ask_ai(
  prompt = "Review this R code and suggest optimizations for better performance and readability",
  model = "google/gemini-2.0-pro",
  context_files = "inefficient_code.R",
  save_to_file = TRUE,
  filename = "optimized_code.Rmd"
)
```

### Example 10: Learning New Techniques
```r
# Learn about advanced R techniques
ask_ai(
  prompt = "Teach me how to use R6 classes with a practical example for data analysis",
  model = "anthropic/claude-3-sonnet",
  save_to_file = TRUE,
  filename = "r6_tutorial.Rmd"
)
```

## Best Practices and Tips

### Effective Prompting
- Be specific about what you want
- Include context about your data structure
- Mention any constraints or requirements
- Ask for explanations along with code

### Model Selection Guide
- **Free models**: Quick questions, simple tasks
- **Premium models**: Complex analysis, detailed explanations
- **Specialized models**: Domain-specific tasks

### File Management
- Use descriptive filenames when saving outputs
- Organize generated .Rmd files in project folders
- Review and test generated code before production use

## Troubleshooting Common Issues

### API Key Issues
```r
# Check if API key is set
if(Sys.getenv("OPENROUTER_API_KEY") == "") {
  message("API key not found. Please set OPENROUTER_API_KEY")
}
```

### Timeout Issues
```r
# Use custom timeout for complex requests
ask_ai(
  prompt = "Generate comprehensive documentation for this package",
  model = "anthropic/claude-3-opus",
  custom_timeout = 120  # 2 minutes
)
```

## Integration with Existing Workflows

### Example 11: Automated Code Documentation
```r
# Document functions in your R scripts
ask_ai(
  prompt = "Generate roxygen2 documentation for all functions in this script",
  model = "google/gemini-2.0-pro",
  context_files = "my_functions.R",
  save_to_file = TRUE,
  filename = "documented_functions.Rmd"
)
```

### Example 12: Research Assistant
```r
# Get help with statistical analysis
ask_ai(
  prompt = "I have survey data with Likert scale responses. 
           Suggest appropriate statistical tests and R code for analysis",
  model = "anthropic/claude-3-sonnet",
  save_to_file = TRUE,
  filename = "survey_analysis_guide.Rmd"
)
```

## Overcoming Memory Limitations

### The Challenge
CodeSparkR doesn't retain memory between separate `ask_ai()` calls. Each prompt is independent, which can be limiting for iterative development or complex multi-step projects.

### Solution: Using Previous Responses as Context

A practical workaround is to save previous responses and use them as context files in subsequent prompts:

#### Example 13: Building on Previous Responses
```r
# Step 1: Initial request
ask_ai(
  prompt = "Create a basic data cleaning function for survey data",
  model = "google/gemini-2.0-pro",
  save_to_file = TRUE,
  filename = "data_cleaning_v1.Rmd"
)

# Step 2: Build upon the previous response
ask_ai(
  prompt = "Improve this data cleaning function by adding validation checks and error handling",
  model = "google/gemini-2.0-pro",
  context_files = "data_cleaning_v1.Rmd",
  save_to_file = TRUE,
  filename = "data_cleaning_v2.Rmd"
)

# Step 3: Further refinement
ask_ai(
  prompt = "Add unit tests for this data cleaning function using testthat",
  model = "anthropic/claude-3-sonnet",
  context_files = c("data_cleaning_v2.Rmd"),
  save_to_file = TRUE,
  filename = "data_cleaning_with_tests.Rmd"
)
```

#### Example 14: Iterative Analysis Development
```r
# Start with exploratory analysis
ask_ai(
  prompt = "Perform exploratory data analysis on customer purchase data",
  model = "google/gemini-2.0-pro",
  save_to_file = TRUE,
  filename = "step1_eda.Rmd"
)

# Build statistical models based on EDA insights
ask_ai(
  prompt = "Based on this EDA, create predictive models for customer behavior",
  model = "anthropic/claude-3-opus",
  context_files = "step1_eda.Rmd",
  save_to_file = TRUE,
  filename = "step2_modeling.Rmd"
)

# Create visualization dashboard
ask_ai(
  prompt = "Create an interactive dashboard to visualize these models and EDA results",
  model = "google/gemini-2.0-pro",
  context_files = c("step1_eda.Rmd", "step2_modeling.Rmd"),
  save_to_file = TRUE,
  filename = "step3_dashboard.Rmd"
)
```

#### Example 15: Code Review and Refinement Chain
```r
# Get initial code review
ask_ai(
  prompt = "Review this R script for best practices and potential improvements",
  model = "anthropic/claude-3-sonnet",
  context_files = "original_script.R",
  save_to_file = TRUE,
  filename = "code_review_comments.Rmd"
)

# Implement suggested improvements
ask_ai(
  prompt = "Implement the suggested improvements from this code review",
  model = "google/gemini-2.0-pro",
  context_files = c("original_script.R", "code_review_comments.Rmd"),
  save_to_file = TRUE,
  filename = "improved_script.Rmd"
)

# Final optimization pass
ask_ai(
  prompt = "Optimize this improved script for performance and add comprehensive documentation",
  model = "anthropic/claude-3-opus",
  context_files = c("original_script.R", "code_review_comments.Rmd", "improved_script.Rmd"),
  save_to_file = TRUE,
  filename = "final_optimized_script.Rmd"
)
```

### Best Practices for Context Chaining

1. **Use descriptive filenames** that indicate the step or version
2. **Save all intermediate responses** to maintain the full context chain
3. **Include multiple context files** when building complex projects
4. **Be explicit in prompts** about what you want the AI to focus on from previous responses
5. **Organize files in project folders** to manage context chains effectively

### Creating a Conversation History Helper

You can create a simple helper function to manage context chains:

```r
# Helper function to manage conversation context
create_context_chain <- function(base_name, step_number) {
  # Generate filename for current step
  current_file <- paste0(base_name, "_step", step_number, ".Rmd")
  
  # Get all previous files in the chain
  if (step_number > 1) {
    previous_files <- paste0(base_name, "_step", 1:(step_number-1), ".Rmd")
    existing_files <- previous_files[file.exists(previous_files)]
    return(list(filename = current_file, context_files = existing_files))
  } else {
    return(list(filename = current_file, context_files = NULL))
  }
}

# Usage example
chain_info <- create_context_chain("data_analysis", 3)

ask_ai(
  prompt = "Refine the analysis based on previous steps",
  model = "google/gemini-2.0-pro",
  context_files = chain_info$context_files,
  save_to_file = TRUE,
  filename = chain_info$filename
)
```

This approach effectively creates a "conversation memory" by maintaining context across multiple AI interactions, making CodeSparkR much more powerful for complex, iterative development tasks.

## Conclusion

CodeSparkR streamlines AI-assisted R development by:
- Eliminating context switching between R and web interfaces
- Providing immediate executable code in .Rmd format
- Supporting file attachments for better context
- Offering access to diverse AI models through a single interface
- Enabling pseudo-memory through context file chaining

The package is particularly valuable for iterative development, learning new techniques, and getting quick solutions to coding challenges within your existing R workflow. With the context chaining technique, you can build complex projects step-by-step while maintaining continuity across AI interactions.