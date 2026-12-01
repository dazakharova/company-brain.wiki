# Company Brain — Design

Design reference based on concept v0.2 (30 November 2026). Mockups use fictional data and describe the intended interface; they do not represent fully implemented screens.

## Interface

- **Style:** navy sidebar, white content area, ember accents, plain tables and clear record details.
- **Navigation:** Devices, Customers and Support guides. Ticket details open from device or customer records; agreements open as their original PDFs.
- **Structure:** searchable lists lead to record pages with related records. Support guides combine search results with a reader.
- **Keep it focused:** show required information and useful actions. Avoid decorative cards, summary counters, extra toolbars and permanent instructional notices.

## Color scheme

For paired values, colors are listed in the same order as their uses.

| Use | Hex value(s) |
| --- | --- |
| Sidebar background / text | `#152B3C` / `#C3CFDA` |
| Active navigation background | `#294152` with an ember marker |
| Links and primary actions / hover | `#B54723` / `#96381A` |
| Content surface / canvas | `#FFFFFF` / `#F6F7F9` |
| Main text / secondary text | `#1B2937` / `#566577` |
| Dividers / control borders | `#D9E0E7` / `#7D8B9B` |
| Active or resolved status: text / background | `#176344` / `#EAF5EE` |
| Open or in-repair status: text / background | `#80510C` / `#FFF5DF` |
| Error text | `#AB3039` |
| Keyboard focus on light / dark surfaces | `#2563EB` / `#91B5FF` |

## Typography and layout

- **Fonts:** system sans-serif; monospace for record IDs.
- **Sizes:** body 14px, page titles 26px, section headings 18px, guide headings 16px, supporting metadata 12px.
- **Spacing:** 4, 8, 12, 16, 24 and 32px. Controls: 40px high. Corner radius: 6px. Avoid shadows and nested cards.
- **Responsive layout:** sidebar 184px wide, becoming a 64px icon rail below 960px. Content padding 32px; horizontal padding 16px below 640px. Tables scroll within their section; guide results move above the reader on compact windows.
- **Target windows:** 1120 × 760 desktop and 640 × 480 compact.

## Shared behavior

- Preserve searches when returning from a record.
- Show loading, empty and error messages only when relevant; provide clear recovery actions.
- Keep status labels readable without relying on color. Use labeled controls, visible keyboard focus and one main heading per view.
- Display original agreement PDFs and published guide content. Keep expired agreements visible; exclude draft and archived guides from ordinary search.

## Mockups

### Device list

<img width="700" alt="01-devices" src="https://github.com/user-attachments/assets/249c796b-2d45-488e-886d-7e4519c9ec41" />

### Device details

<img width="700" alt="02-device-record" src="https://github.com/user-attachments/assets/135dc219-2e29-46af-a339-e2a6b467bfc8" />

### Customer list

<img width="700" alt="03-customers" src="https://github.com/user-attachments/assets/883a3748-fe42-4a13-a9ce-2fb2410a5804" />

### Customer details

<img width="700" alt="04-customer-record" src="https://github.com/user-attachments/assets/4e8398a8-1b8c-4605-929d-abdcc9b1b063" />

### Ticket details

<img width="700" alt="05-ticket-record" src="https://github.com/user-attachments/assets/feca93d5-6517-4030-8921-5e0a53fb7465" />

### Guide search and reader

<img width="700" alt="06-support-guides" src="https://github.com/user-attachments/assets/3bc755b8-eaac-4975-9b88-88631661995b" />

### Compact device details

<img width="640" alt="07-compact-device" src="https://github.com/user-attachments/assets/fd3ae7a8-76d9-4524-a083-dcd7d90c3eb8" />

### Compact customer details

<img width="640" alt="08-compact-customer" src="https://github.com/user-attachments/assets/5665e262-daa0-4c58-bd94-ccad24374241" />

### Compact guide search and reader

<img width="640" alt="09-compact-guides" src="https://github.com/user-attachments/assets/577aeb43-d4c6-4d8a-bde0-ef8f6118785e" />
