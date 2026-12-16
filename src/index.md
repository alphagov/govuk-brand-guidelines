---
order: 0
title: GOV.UK Brand Guidelines
layout: homepage.njk
mainClasses: 'app-homepage'
---

{% breakOut {classes: "app-homepage-masthead"} %}

{% grid { columns: { desktop: 3 }, classes: "govuk-!-margin-0" } %}
{% gridCell { span: 2 } %}

# How to use the GOV.UK brand

Help users find, understand and trust the GOV.UK brand. Meet their needs across different channels and contexts.

{% endgridCell %}
{% endgrid %}

{% endbreakOut %}

<div class="app-homepage-section app-homepage-section--desktop-columns">

{% from "service-navigation.njk" import appServiceNavigation %}
{{ appServiceNavigation({
  pages: collections.serviceNavigationPages,
  renderedPageUrl: page.url
})}}

<div>

## Key elements

{% grid {columns: { mobile: 1, tablet: 2 } } %}
{% linkCard {titleContainer: 'h3', title: 'Graphic device', description: 'Using the dot as a guide and companion in images and videos.', icon: './graphic-device-icon.svg', iconBackgroundColour: '#106165', href: ('/graphic-device/' | url) } %}
{% linkCard {titleContainer: 'h3', title: 'Logo system', description: 'How the GOV.UK wordmark and crown work together in different contexts.', icon: './logo-system.svg', iconBackgroundColour: '#0F7A52', href: ('/logo-system/' | url) } %}
{% linkCard {titleContainer: 'h3', title: 'Colour', description: 'Core brand colours, palettes and contrast requirements for accessibility.', icon: './colour.svg', iconBackgroundColour: '#54319f', href: ('/colour/' | url) } %}
{% linkCard {titleContainer: 'h3', title: 'Typography', description: 'Which typeface and font to use, and how to use them.', icon: './typography.svg', iconBackgroundColour: '#651b3e', href: ('/typography/' | url) } %}
{% linkCard {titleContainer: 'h3', title: 'Data', description: 'Principles for creating GOV.UK-branded charts and visualisations.', icon: './data.svg', iconBackgroundColour: '#158187', href: ('/data/' | url) } %}
{% linkCard {titleContainer: 'h3', title: 'Illustration', description: 'Principles and guides for creating GOV.UK branded illustrations.', icon: './illustration.svg', iconBackgroundColour: '#CA3535', href: ('/illustration/' | url) } %}
{% linkCard {titleContainer: 'h3', title: 'Icons', description: 'Principles and guides for creating icons across all channels.', icon: './icons.svg', iconBackgroundColour: '#54319F', href: ('/icons/' | url) } %}
{% linkCard {titleContainer: 'h3', title: 'GOV.UK One Login', description: 'Principles for using the GOV.UK One Login brand across various channels.', icon: './gov-uk-one-login.svg', iconBackgroundColour: '#0f385c', href: ('/gov-uk-one-login/' | url) } %}
{% linkCard {titleContainer: 'h3', title: 'Brand in use', description: 'One brand. Many places.', icon: './brand-in-use.svg', iconBackgroundColour: '#1d70b8', href: ('/brand-in-use/' | url) } %}
{% endgrid %}

</div>

</div>

{% grid { columns: { desktop: 3 }, classes: "app-homepage-section" } %}
{% gridCell { span: { desktop: 2 } } %}

## Using the GOV.UK brand

These guidelines show government teams how to apply the brand on official GOV.UK channels.

{% endgridCell %}
{% endgrid %}

{% grid { columns: { tablet: 2, desktop: 3 }, classes: "app-homepage-section app-homepage-section--top-border" } %}
{% gridCell %}

## Get brand assets

You can find and download brand element and asset files in [the govuk-brand-assets repository on GitHub](https://github.com/alphagov/govuk-brand-assets).

{% endgridCell %}
{% gridCell { span: { desktop: 2 } } %}

## Need help?

If your service is part of the [GOV.UK Proposition](https://www.gov.uk/government/publications/govuk-proposition/govuk-proposition) and you have a question about how to apply the brand guidelines, contact the team at [govuk-brand-team@dsit.gov.uk](mailto:govuk-brand-team@dsit.gov.uk).

{% endgridCell %}
{% endgrid %}
