# Beefree JSON Structure Reference

**Last Updated:** 2025-12-10
**Purpose:** Document the Beefree JSON format for email template design

## Overview

Beefree (formerly BEE) is a visual email editor that stores designs in a JSON format. This document describes the structure used by the Beefree SDK integrated in the Scoopi CMS.

---

## 1. Top-Level Structure

The Beefree JSON has a single root object with a `page` property:

```json
{
  "page": {
    "body": { ... },          // Page properties and content rows
    "description": "",        // Template description
    "template": { ... },      // Template metadata
    "title": "Template Name"  // Template title
  }
}
```

---

## 2. Page Body Structure

The `page.body` object contains the page-level styling and all content rows:

```json
{
  "body": {
    "container": {
      "style": {
        "background-color": "#f4f4f4"
      }
    },
    "content": {
      "computedStyle": {
        "messageBackgroundColor": "transparent",
        "messageWidth": "600px",
        "rowStylesMap": {},
        "rowsBackgroundImage": [],
        "hideContentOnAmp": [],
        "hideContentOnDesktop": [],
        "hideContentOnMobile": [],
        "linkColor": "#667eea"
      },
      "style": {
        "color": "#000000",
        "font-family": "Arial, Helvetica, sans-serif"
      }
    },
    "rows": [ ... ],
    "type": "mailup-bee-page-properties"
  }
}
```

### Key Properties:

| Property | Description |
|----------|-------------|
| `container.style.background-color` | Outer email background color |
| `content.computedStyle.messageWidth` | Email content width (typically "600px") |
| `content.style.color` | Default text color |
| `content.style.font-family` | Default font family |
| `rows` | Array of row objects containing all content |
| `type` | Always "mailup-bee-page-properties" |

---

## 3. Template Metadata

```json
{
  "template": {
    "name": "scoopi-template",
    "type": "basic",
    "version": "2.0.0"
  }
}
```

---

## 4. Row Structure

Each row contains columns which contain modules (content blocks):

```json
{
  "columns": [ ... ],           // Array of column objects
  "container": {
    "style": {
      "background-color": "#ffffff",
      "background-image": "none",
      "background-position": "top left",
      "background-repeat": "no-repeat"
    }
  },
  "content": {
    "computedStyle": {
      "hideContentOnDesktop": false,
      "hideContentOnMobile": false,
      "rowColStackOnMobile": true,
      "rowReverseColStackOnMobile": false,
      "verticalAlign": "top"
    },
    "style": {
      "background-color": "transparent",
      "background-image": "none",
      "background-position": "top left",
      "background-repeat": "no-repeat",
      "color": "#000000",
      "width": "600px"
    }
  },
  "locked": false,
  "type": "one-column-empty",
  "uuid": "row-unique-id"
}
```

### Row Types:

| Type | Description |
|------|-------------|
| `one-column-empty` | Single full-width column |
| `two-column-empty` | Two equal columns |
| `three-column-empty` | Three equal columns |
| `four-column-empty` | Four equal columns |

### Row Style Options:

For gradient backgrounds:
```json
{
  "container": {
    "style": {
      "background-color": "#667eea",
      "background-image": "linear-gradient(135deg, #667eea 0%, #764ba2 100%)"
    }
  }
}
```

---

## 5. Column Structure

Columns contain modules and define their grid width:

```json
{
  "grid-columns": 12,          // Grid width (1-12, total must equal 12)
  "modules": [ ... ],          // Array of module objects
  "style": {
    "background-color": "transparent",
    "border-bottom": "0px solid transparent",
    "border-left": "0px solid transparent",
    "border-right": "0px solid transparent",
    "border-top": "0px solid transparent",
    "padding-bottom": "0px",
    "padding-left": "0px",
    "padding-right": "0px",
    "padding-top": "0px"
  },
  "uuid": "column-unique-id"
}
```

### Grid Column Examples:

| Layout | grid-columns |
|--------|--------------|
| Full width | 12 |
| Half width | 6 |
| One-third | 4 |
| Two-thirds | 8 |
| Quarter | 3 |

---

## 6. Module Types

### 6.1 Text Module

```json
{
  "descriptor": {
    "computedStyle": {
      "hideContentOnDesktop": false,
      "hideContentOnMobile": false
    },
    "style": {
      "padding-bottom": "10px",
      "padding-left": "10px",
      "padding-right": "10px",
      "padding-top": "10px"
    },
    "text": {
      "computedStyle": {
        "linkColor": "#0068A5"
      },
      "html": "<div>Your HTML content here</div>",
      "style": {
        "color": "#333333",
        "font-family": "Arial, Helvetica, sans-serif",
        "line-height": "150%"
      }
    }
  },
  "locked": false,
  "type": "mailup-bee-newsletter-modules-text",
  "uuid": "text-module-id"
}
```

### 6.2 Button Module

```json
{
  "descriptor": {
    "button": {
      "href": "{{buttonUrl}}",
      "label": "Button Text",
      "style": {
        "background-color": "#667eea",
        "border-bottom": "0px solid transparent",
        "border-left": "0px solid transparent",
        "border-radius": "5px",
        "border-right": "0px solid transparent",
        "border-top": "0px solid transparent",
        "color": "#ffffff",
        "direction": "ltr",
        "font-family": "Arial, Helvetica, sans-serif",
        "font-size": "16px",
        "font-weight": "bold",
        "letter-spacing": "0px",
        "line-height": "200%",
        "max-width": "100%",
        "padding-bottom": "12px",
        "padding-left": "30px",
        "padding-right": "30px",
        "padding-top": "12px",
        "text-align": "center",
        "width": "auto"
      }
    },
    "computedStyle": {
      "hideContentOnDesktop": false,
      "hideContentOnMobile": false
    },
    "style": {
      "padding-bottom": "10px",
      "padding-left": "10px",
      "padding-right": "10px",
      "padding-top": "10px",
      "text-align": "center"
    }
  },
  "locked": false,
  "type": "mailup-bee-newsletter-modules-button",
  "uuid": "button-module-id"
}
```

### 6.3 Image Module

```json
{
  "descriptor": {
    "computedStyle": {
      "hideContentOnDesktop": false,
      "hideContentOnMobile": false
    },
    "image": {
      "alt": "Image description",
      "href": "",
      "src": "https://example.com/image.png",
      "style": {
        "width": "100%"
      }
    },
    "style": {
      "padding-bottom": "10px",
      "padding-left": "10px",
      "padding-right": "10px",
      "padding-top": "10px",
      "text-align": "center"
    }
  },
  "locked": false,
  "type": "mailup-bee-newsletter-modules-image",
  "uuid": "image-module-id"
}
```

### 6.4 Divider Module

```json
{
  "descriptor": {
    "computedStyle": {
      "hideContentOnDesktop": false,
      "hideContentOnMobile": false
    },
    "divider": {
      "style": {
        "border-top": "1px solid #e0e0e0",
        "width": "100%"
      }
    },
    "style": {
      "padding-bottom": "10px",
      "padding-left": "10px",
      "padding-right": "10px",
      "padding-top": "10px"
    }
  },
  "locked": false,
  "type": "mailup-bee-newsletter-modules-divider",
  "uuid": "divider-module-id"
}
```

### 6.5 Spacer Module

```json
{
  "descriptor": {
    "computedStyle": {
      "hideContentOnDesktop": false,
      "hideContentOnMobile": false
    },
    "spacer": {
      "style": {
        "height": "20px"
      }
    },
    "style": {
      "padding-bottom": "0px",
      "padding-left": "0px",
      "padding-right": "0px",
      "padding-top": "0px"
    }
  },
  "locked": false,
  "type": "mailup-bee-newsletter-modules-spacer",
  "uuid": "spacer-module-id"
}
```

### 6.6 HTML Module (Custom HTML)

```json
{
  "descriptor": {
    "computedStyle": {
      "hideContentOnDesktop": false,
      "hideContentOnMobile": false
    },
    "html": {
      "html": "<table width=\"100%\">...</table>"
    },
    "style": {
      "padding-bottom": "10px",
      "padding-left": "10px",
      "padding-right": "10px",
      "padding-top": "10px"
    }
  },
  "locked": false,
  "type": "mailup-bee-newsletter-modules-html",
  "uuid": "html-module-id"
}
```

---

## 7. Complete Base Template

This is the complete base template structure used by the Scoopi CMS:

```json
{
  "page": {
    "body": {
      "container": {
        "style": {
          "background-color": "#f4f4f4"
        }
      },
      "content": {
        "computedStyle": {
          "messageBackgroundColor": "transparent",
          "messageWidth": "600px",
          "rowStylesMap": {},
          "rowsBackgroundImage": [],
          "hideContentOnAmp": [],
          "hideContentOnDesktop": [],
          "hideContentOnMobile": [],
          "linkColor": "#667eea"
        },
        "style": {
          "color": "#333333",
          "font-family": "Arial, Helvetica, sans-serif"
        }
      },
      "rows": [],
      "type": "mailup-bee-page-properties"
    },
    "description": "",
    "template": {
      "name": "scoopi-template",
      "type": "basic",
      "version": "2.0.0"
    },
    "title": "Email Template"
  }
}
```

---

## 8. Scoopi Color Palette for Templates

| Purpose | Color | Hex Code | Usage |
|---------|-------|----------|-------|
| Primary | Purple | `#667eea` | Headers, buttons, links |
| Primary Gradient End | Purple | `#764ba2` | Header gradients |
| Success | Green | `#10b981` | Success messages, receipts |
| Success Dark | Green | `#059669` | Success gradients |
| Warning | Amber | `#f59e0b` | Reminders, warnings |
| Warning Dark | Amber | `#d97706` | Warning gradients |
| Error | Red | `#ef4444` | Urgent notices, errors |
| Error Dark | Red | `#dc2626` | Error gradients |
| Party | Pink | `#ec4899` | Party bookings |
| Party Dark | Pink | `#db2777` | Party gradients |
| Info | Blue | `#3b82f6` | Password reset, info |
| Background | Gray | `#f4f4f4` | Outer email background |
| Content BG | White | `#ffffff` | Content area background |
| Box BG | Light Gray | `#f8f9fa` | Details boxes |
| Text | Dark Gray | `#333333` | Body text |
| Text Muted | Gray | `#666666` | Footer text |

---

## 9. Common Row Patterns

### 9.1 Header Row (Gradient Background)

```json
{
  "columns": [
    {
      "grid-columns": 12,
      "modules": [
        {
          "descriptor": {
            "style": {
              "padding-bottom": "30px",
              "padding-left": "30px",
              "padding-right": "30px",
              "padding-top": "30px"
            },
            "text": {
              "html": "<div style=\"text-align: center;\"><h1 style=\"color: #ffffff; font-size: 28px; margin: 0;\">Header Title</h1><p style=\"color: rgba(255,255,255,0.9); font-size: 16px; margin: 10px 0 0 0;\">Subtitle text</p></div>",
              "style": {
                "color": "#ffffff",
                "font-family": "Arial, Helvetica, sans-serif"
              }
            }
          },
          "type": "mailup-bee-newsletter-modules-text",
          "uuid": "header-text"
        }
      ],
      "style": {},
      "uuid": "header-column"
    }
  ],
  "container": {
    "style": {
      "background-color": "#667eea",
      "background-image": "linear-gradient(135deg, #667eea 0%, #764ba2 100%)"
    }
  },
  "content": {
    "style": {
      "background-color": "transparent",
      "width": "600px"
    }
  },
  "type": "one-column-empty",
  "uuid": "header-row"
}
```

### 9.2 Content Text Row

```json
{
  "columns": [
    {
      "grid-columns": 12,
      "modules": [
        {
          "descriptor": {
            "style": {
              "padding-bottom": "10px",
              "padding-left": "30px",
              "padding-right": "30px",
              "padding-top": "20px"
            },
            "text": {
              "html": "<p>Hi {{customerName}},</p><p>Your content here...</p>",
              "style": {
                "color": "#333333",
                "font-family": "Arial, Helvetica, sans-serif",
                "line-height": "150%"
              }
            }
          },
          "type": "mailup-bee-newsletter-modules-text",
          "uuid": "content-text"
        }
      ],
      "uuid": "content-column"
    }
  ],
  "container": {
    "style": {
      "background-color": "#ffffff"
    }
  },
  "content": {
    "style": {
      "width": "600px"
    }
  },
  "type": "one-column-empty",
  "uuid": "content-row"
}
```

### 9.3 Details Box Row

```json
{
  "columns": [
    {
      "grid-columns": 12,
      "modules": [
        {
          "descriptor": {
            "style": {
              "padding-bottom": "15px",
              "padding-left": "30px",
              "padding-right": "30px",
              "padding-top": "15px"
            },
            "text": {
              "html": "<div style=\"background: #f8f9fa; padding: 20px; border-radius: 8px; border-left: 4px solid #667eea;\"><h3 style=\"margin: 0 0 15px 0; color: #667eea;\">Booking Details</h3><table width=\"100%\" style=\"border-collapse: collapse;\"><tr><td style=\"padding: 10px 0; border-bottom: 1px solid #e0e0e0; font-weight: bold; color: #667eea;\">Reference:</td><td style=\"padding: 10px 0; border-bottom: 1px solid #e0e0e0;\">{{referenceNumber}}</td></tr></table></div>",
              "style": {
                "color": "#333333",
                "font-family": "Arial, Helvetica, sans-serif"
              }
            }
          },
          "type": "mailup-bee-newsletter-modules-text",
          "uuid": "details-text"
        }
      ],
      "uuid": "details-column"
    }
  ],
  "container": {
    "style": {
      "background-color": "#ffffff"
    }
  },
  "type": "one-column-empty",
  "uuid": "details-row"
}
```

### 9.4 Button Row

```json
{
  "columns": [
    {
      "grid-columns": 12,
      "modules": [
        {
          "descriptor": {
            "button": {
              "href": "{{viewBookingUrl}}",
              "label": "View My Booking",
              "style": {
                "background-color": "#667eea",
                "border-radius": "5px",
                "color": "#ffffff",
                "font-family": "Arial, Helvetica, sans-serif",
                "font-size": "16px",
                "font-weight": "bold",
                "padding-bottom": "12px",
                "padding-left": "30px",
                "padding-right": "30px",
                "padding-top": "12px"
              }
            },
            "style": {
              "padding-bottom": "20px",
              "padding-left": "30px",
              "padding-right": "30px",
              "padding-top": "20px",
              "text-align": "center"
            }
          },
          "type": "mailup-bee-newsletter-modules-button",
          "uuid": "button-module"
        }
      ],
      "uuid": "button-column"
    }
  ],
  "container": {
    "style": {
      "background-color": "#ffffff"
    }
  },
  "type": "one-column-empty",
  "uuid": "button-row"
}
```

### 9.5 Alert Box Row (Warning)

```json
{
  "columns": [
    {
      "grid-columns": 12,
      "modules": [
        {
          "descriptor": {
            "style": {
              "padding-bottom": "15px",
              "padding-left": "30px",
              "padding-right": "30px",
              "padding-top": "15px"
            },
            "text": {
              "html": "<div style=\"background: #fef3c7; padding: 20px; border-radius: 8px; border-left: 4px solid #f59e0b;\"><p style=\"margin: 0 0 10px 0; color: #92400e; font-weight: bold;\">Warning Title</p><p style=\"margin: 0; color: #92400e;\">Warning message text here.</p></div>",
              "style": {
                "color": "#333333",
                "font-family": "Arial, Helvetica, sans-serif"
              }
            }
          },
          "type": "mailup-bee-newsletter-modules-text",
          "uuid": "alert-text"
        }
      ],
      "uuid": "alert-column"
    }
  ],
  "container": {
    "style": {
      "background-color": "#ffffff"
    }
  },
  "type": "one-column-empty",
  "uuid": "alert-row"
}
```

### 9.6 Footer Row

```json
{
  "columns": [
    {
      "grid-columns": 12,
      "modules": [
        {
          "descriptor": {
            "style": {
              "padding-bottom": "20px",
              "padding-left": "30px",
              "padding-right": "30px",
              "padding-top": "20px"
            },
            "text": {
              "html": "<div style=\"text-align: center; color: #666666; font-size: 12px;\"><p>{{locationAddress}}</p><p>This email was sent to {{customerEmail}}</p></div>",
              "style": {
                "color": "#666666",
                "font-family": "Arial, Helvetica, sans-serif",
                "font-size": "12px",
                "line-height": "150%"
              }
            }
          },
          "type": "mailup-bee-newsletter-modules-text",
          "uuid": "footer-text"
        }
      ],
      "uuid": "footer-column"
    }
  ],
  "container": {
    "style": {
      "background-color": "#f4f4f4"
    }
  },
  "type": "one-column-empty",
  "uuid": "footer-row"
}
```

---

## 10. UUID Generation

UUIDs in Beefree templates should be unique strings. The recommended format is:

```
{element-type}-{descriptive-name}-{random-suffix}
```

Examples:
- `row-header-abc123`
- `column-main-def456`
- `text-greeting-ghi789`
- `button-cta-jkl012`

For seed data, use descriptive, deterministic IDs:
- `row-booking-header`
- `column-booking-details`
- `text-booking-greeting`
- `button-view-booking`

---

## 11. Variable Placeholders

Beefree preserves Handlebars-style variables in the HTML content:

```html
<p>Hi {{customerName}},</p>
<p>Your booking reference is: {{referenceNumber}}</p>
```

Conditional blocks also work:
```html
{{#if hasValidWaiver}}
<p>Waiver completed!</p>
{{else}}
<p>Please complete your waiver.</p>
{{/if}}
```

---

## 12. Implementation Notes

1. **Preserve HTML Structure**: When editing in Beefree, the HTML structure within text modules is preserved.

2. **Mobile Responsiveness**: Set `rowColStackOnMobile: true` in row content to stack columns on mobile devices.

3. **Locked Modules**: Set `locked: true` to prevent users from editing specific modules.

4. **Hide on Desktop/Mobile**: Use `hideContentOnDesktop` and `hideContentOnMobile` in computedStyle to show different content per device.

5. **Link Colors**: The `linkColor` in text computedStyle controls the color of anchor tags.

6. **Image Hosting**: Images must be hosted on a publicly accessible URL.

---

**Last Review Date:** 2025-12-10
**Status:** Complete - Phase 1 Reference Documentation
