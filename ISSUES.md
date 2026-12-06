# Good first issues

## Find a primary source for CTSS passwords

**Labels:** `good first issue`, `documentation`

**Description:** Find an original CTSS manual, paper, or project record that documents password use and dates it. Do not use a publication date as the adoption date unless the source says so.

**Acceptance criteria:**

- The primary source confirms both the event and its date.
- The timeline diagram and table use the same milestone and date precision.
- If the source does not confirm the date, leave the timeline unchanged and record the research in the issue.

## Date the Active Directory launch

**Labels:** `good first issue`, `documentation`

**Description:** Find a Microsoft source that ties the Active Directory launch to a date. Distinguish the launch from later documentation updates.

**Acceptance criteria:**

- A Microsoft primary source confirms the launch and its date.
- The diagram and table contain matching entries, and the row cites that source.
- If no Microsoft page dates the launch, leave the timeline unchanged and record the research in the issue.

## Date the FIDO UAF specification

**Labels:** `good first issue`, `documentation`

**Description:** The timeline covers U2F but not UAF. Find a FIDO Alliance page that states a UAF 1.0 publication or approval date, and add the milestone.

**Acceptance criteria:**

- A FIDO Alliance page names UAF and gives the date.
- The diagram and table contain matching entries, and the row cites that page.
- If no page dates it, leave the timeline unchanged and record the research in the issue.

## Draw a RADIUS exchange

**Labels:** `good first issue`, `documentation`, `diagram`

**Description:** Add a Markdown page with a Mermaid sequence diagram of a RADIUS exchange. Use [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865) to check the participants and message order.

**Acceptance criteria:**

- The diagram shows the RADIUS client, server, request, and a documented response.
- The page cites RFC 2865 and states which exchange it shows.
- The README links to the page, and `timeline.md` still contains only one diagram.
