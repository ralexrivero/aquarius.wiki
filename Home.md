# Aquarius CSS

## introduction
Aquarisu Name is a CSS framework designed to help developers create responsive and mobile-first web applications quickly and easily. It comes with a set of pre-defined CSS classes and JavaScript components that can be used out of the box or customized to suit your needs.
Features

    Responsive grid system
    Typography
    Buttons
    Forms
    Navigation
    Modals
    Alerts
    and more!

Browser Support

Framework Name is designed to work in the latest versions of the following browsers:

    Google Chrome
    Mozilla Firefox
    Apple Safari
    Microsoft Edge
    Internet Explorer 11

Getting Started
Installation

To use Framework Name, simply include the following code in the <head> section of your HTML file:

html

<link rel="stylesheet" href="path/to/framework-name.css">

Alternatively, you can use the minified version for production:

html

<link rel="stylesheet" href="path/to/framework-name.min.css">

Usage
Grid System

The grid system in Framework Name is based on a 12-column layout. To create a row, use the .row class, and to create a column, use the .col class. Columns can be sized using the .col-{size} classes, where {size} is a number between 1 and 12.

For example, to create a row with two columns, each taking up 6 columns on desktop devices, use the following code:

html

<div class="row">
  <div class="col-md-6">Column 1</div>
  <div class="col-md-6">Column 2</div>
</div>

Typography

Framework Name comes with a set of pre-defined typography classes that can be used to style text. These include:

    .h1 - .h6: Headings
    .lead: Larger font size for lead paragraphs
    .text-muted: Muted text for low-priority content
    .text-primary: Text color for primary content
    .text-secondary: Text color for secondary content

For example, to create a heading, use one of the .h1 to .h6 classes:

html

<h1 class="h1">Heading 1</h1>
<h2 class="h2">Heading 2</h2>
<h3 class="h3">Heading 3</h3>
<h4 class="h4">Heading 4</h4>
<h5 class="h5">Heading 5</h5>
<h6 class="h6">Heading 6</h6>

Buttons

Framework Name provides a set of pre-defined button styles that can be used to create buttons. These include:

    .btn: Basic button
    .btn-primary: Primary button
    .btn-secondary: Secondary button
    .btn-success: Success button
    .btn-danger: Danger button
    .btn-warning: Warning button
    .btn-info: Info button
    .btn-light: Light button
    .btn-dark: Dark button
    .btn-link: Link button

For example, to create a primary button, use the .btn-primary class:

html

<button class="btn btn-primary">Primary Button</button>

Forms

Framework Name provides a set of pre-defined form styles that can be used to create forms. These include:

    .form-control: Input fields
    .form-check: Checkbox and radio buttons
    .form-group: Form group containing label and input
    .form-label: Form label









Introduction

Welcome to the documentation for Aquarius CSS framework! Our framework is designed to make it easy for developers to create beautiful and responsive web pages quickly and efficiently. In this guide, you will learn how to use the framework's various classes and utilities to build your own web pages.
Getting Started

To get started with our CSS framework, you first need to include the CSS file in your HTML document. You can do this by adding the following line to your document's head section:

html

<link rel="stylesheet" href="path/to/css/file">

Replace "path/to/css/file" with the actual path to the CSS file in your project.

Once you have included the CSS file, you can start using the framework's classes and utilities to style your HTML elements.
Layout

Our framework provides a flexible and responsive grid system that allows you to create complex layouts with ease. To use the grid system, simply create a container element and add rows and columns using the classes provided.

html

<div class="container">
  <div class="row">
    <div class="col-md-6">Column 1</div>
    <div class="col-md-6">Column 2</div>
  </div>
</div>

In the above example, we have a container element with a row that contains two columns. The columns are sized to take up 6 out of 12 columns on medium-sized screens.

The classes for the grid system are based on the following screen sizes:

    xs: Extra small screens (less than 576px)
    sm: Small screens (576px and up)
    md: Medium screens (768px and up)
    lg: Large screens (992px and up)
    xl: Extra large screens (1200px and up)

For example, "col-md-6" creates a column that is 6 out of 12 columns wide on medium-sized screens.
Utilities

Our framework provides a variety of utility classes that allow you to style HTML elements quickly and easily. These classes can be used to set colors, fonts, margins, and more.

Here are some examples of utility classes:

    .bg-primary: Sets the background color to the primary color defined in the CSS file.
    .text-center: Centers the text horizontally.
    .my-4: Sets the top and bottom margins to 4 units.

You can combine utility classes to create complex styles. For example, to create a button with a blue background color, white text, and a margin on all sides, you can use the following HTML:

html

<button class="btn bg-primary text-white my-4">Click me!</button>

Typography

Our framework includes styles for various typographic elements, including headings, paragraphs, and lists. To use these styles, simply add the appropriate class to your HTML element.

Here are some examples:

    .h1: Styles the element as a first-level heading.
    .lead: Styles the element as a lead paragraph.
    .list-group: Styles the element as a list group.

Forms

Our framework includes styles for various form elements, including input fields, buttons, and labels. To use these styles, simply add the appropriate class to your HTML element.

Here are some examples:

    .form-control: Styles the element as a form control.
    .btn: Styles the element as a button.