AI Assistant Usage, Satisfaction & Cost Analysis

    This project analyzes user interaction data from an AI assistant platform to understand usage behavior, satisfaction drivers, and cost efficiency. It combines exploratory data analysis (EDA), visualization, and predictive modeling to evaluate whether system level metrics can reliably predict user satisfaction.

    THe project concludes that while usage patterns and cost metrics reveal meaningful behavioral insights, user satisfaction is not well explained by quantitative interaction features alone, highlighting the importance of qualitative response quality in AI systems.

Exploratory Data Analysis

    Usage Patterns
        Device usage varies by task type, with Desktop favored for research and coding tasks.
        Late Night and Evening show the highest interaction volumes.
        Mobile sessions tend to last longer than desktop sessions.
    Prompt & Model Behavior
        Most prompts fall between 50-175 token across all assistant models.
        Prompt length distributions are similar across models, suggesting model choice is not driven by prompt size alone.
    Satisfaction Insights
        Satisfaction varies slightly by device and assistant model.
        Correlation analysis shows very weak relationships between satisfaction and:
            Prompt length
            Session length
            Token usage

Efficiency & Cost Analysis
    Token usage varies signidicantly across assistant models.
    Higher token usage does not consistently result in higher satisfaction.

Predictive Modeling
    Linear Regression
    Random Forest Regression
    Both models failed to outperform a baseline mean prediction, indicating that satisfaction cannot be reliably predicted using system level interaction metrics alone.

Feature Importance
    The most influential features were:
        Tokens used
        Session length
        Prompt length
    Categorical features contribute minimally to prediction performance.

Key Findings
    System usage metrics are poor predictors of user satisfaction.
    Satisfaction appears to be driven by qualitative factors not captured in the dataset.
    Cost efficiency and satisfaction are not strongly correlated.
    Negative modeling results provide meaningful insights into the limitations of quantitative metrics for subjective outcomes.