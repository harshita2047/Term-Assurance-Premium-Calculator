# Term Assurance Premium Calculator

## Overview

The **Term Assurance Premium Calculator** is a project designed to calculate the estimated premium payable for a term life insurance policy based on key customer and policy-related parameters.

The calculator aims to simplify the premium estimation process by considering factors such as the policyholder's age, sum assured, policy term, expenses and other relevant risk factors.

This project demonstrates the application of financial calculations and programming logic in the insurance domain.

## Features

- **Premium Calculation:** Estimates the premium payable for a term assurance policy.
- **Customizable Inputs:** Allows users to enter relevant policyholder and policy details.
- **Flexible Policy Parameters:** Supports different sum assured amounts and policy terms.
- **User-Friendly Interface:** Provides a simple and accessible way to estimate insurance premiums.
- **Instant Results:** Displays calculated premium estimates based on user inputs.

## Input Parameters

The calculator considers the following inputs:

| Parameter | Description |
|---|---|
| Age | Age of the policyholder |
| Sum Assured | Total life cover selected |
| Policy Term | Duration of the insurance coverage |
| Interest Rate | The current market rate of interest according to which cash flows are discounted |
| Expenses | Initial and renewal expenses |
| Commission Rate | Commission as a percentage of annual premium |
| Mortality Multiplier | Adjusts base mortality rates for health conditions or lifestyle-related risks |

## Model Assumptions

The premium calculations are based on the following assumptions:

1. Initial expenses and renewal expenses are fixed amounts.
2. There is a select period of 2 years starting from the entry year.
3. No lapses are assumed during the policy term.
4. The death benefit is paid at the end of the year of death.

## Calculation Methodology

The premium calculation is based on the **Equivalence Principle**, under which the present value of expected premium income is equated to the present value of expected outgo.

The calculator uses the following relationships:

**1. Net Premium Calculation**
EPV(Net Premiums) = EPV(Death Benefits)

The net premium is calculated by equating the expected present value of premium income to the expected present value of death benefits.

**2. Gross Premium Calculation**
EPV(Gross Premiums) = EPV(Death Benefits)+ EPV(Expenses)+ EPV(Commission)

The gross premium accounts for the expected present value of death benefits, expenses and commission payable over the policy term.

The expected cash flows are discounted using the specified interest rate, while mortality assumptions are adjusted using the mortality multiplier.

## How to Use

1. Open the Excel-based premium calculator.
2. Enter the required policyholder and policy details.
3. Specify the desired sum assured.
4. Enter the policy term and applicable interest rate.
5. Provide the initial and renewal expense assumptions.
6. Enter the applicable commission rate and mortality multiplier.
7. View the calculated net and gross premiums.

## Project Objectives

- Understand the application of the Equivalence Principle in term assurance premium calculations.
- Apply the AM92 Mortality Table to estimate mortality-related cash flows.
- Calculate Net and Gross Premiums using the Expected Present Value (EPV) approach.
- Understand the impact of age and different actuarial assumptions on premium calculations.
- Perform sensitivity testing to analyse how changes in individual assumptions affect the calculated premiums.
- Apply Excel functions to develop a structured and interactive premium estimation framework.

  ## Age Analysis & Sensitivity Testing

### Age Analysis
Analysed how the calculated term assurance premium varies with the policyholder's age, demonstrating the relationship between increasing age and mortality risk.

### Sensitivity Testing
Performed sensitivity analysis by increasing and decreasing one input assumption at a time while keeping other assumptions constant, to examine the impact of changes in individual parameters on the calculated premium.

## Limitations

- Premium estimates depend on the accuracy of the underlying assumptions and mortality tables.
- Actual insurance premiums may differ based on underwriting requirements and insurer-specific pricing.
- The calculator may not account for every underwriting factor or policy condition.
- Tax treatment and additional charges may vary depending on the product and jurisdiction.

## Disclaimer

This project is developed for **educational and demonstration purposes only**. The calculated premiums are indicative estimates and should not be considered official insurance quotations or financial advice.

Actual term assurance premiums are subject to insurer-specific underwriting guidelines, product terms, and applicable regulations.

## Further Enhancements

The following enhancements could improve the calculator's functionality and make the model more comprehensive:

- Replace the practice mortality table with a documented public mortality table.
- Incorporate policyholder lapses to account for policies where premium payments are discontinued.
- Introduce additional features such as taxes, different underwriting classes and monthly premium payment options.
- Implement validation tests to identify incorrect inputs and flag unexpected calculation results.

  ## Mortality data:
AM92 assured lives table (UK experience, 1991–94), Continuous Mortality Investigation, published in CMI Report 17 (1999), © Institute and Faculty of Actuaries. The table is not included in this repository.

## Author

**HARSHITA GOEL**

[GitHub Profile](https://github.com/harshita2047)
