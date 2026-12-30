---
tags:
  - meeting-note
  - phd
  - individual-meeting
date: <% tp.date.now("YYYY-MM-DD") %>
---
<%*
let lastMeetingHeader = "# Last Meeting";
try {
    // --- 1. RENAME AND MOVE FILE ---
    const folderPath = "Meeting Notes/PhD Meetings";
    const newName = tp.date.now("YYYY-MM-DD");
    
    if (tp.file.title !== newName) {
        await tp.file.move(`${folderPath}/${newName}`);
    }

    // --- 2. FIND PREVIOUS NOTE ---
    const files = app.vault.getMarkdownFiles().filter(file => file.parent.path === folderPath);
    const sortedFiles = files.sort((a, b) => b.basename.localeCompare(a.basename));
    const previousFiles = sortedFiles.filter(f => f.basename !== newName);
    const lastFile = previousFiles[0];

    // Variables to hold extracted text
    let lastMeetingContent = "- No previous notes found.";
    let currentAgendaContent = "- "; 
    let keepInMindContent = "";

    if (lastFile) {
        // Update the header with the link to the last file
        lastMeetingHeader = `# Last Meeting ([[${lastFile.basename}]])`;
        
        const content = await app.vault.read(lastFile);

        // Helper function to extract sections
        const extractSection = (sourceText, headerName) => {
            if (!sourceText.includes(headerName)) return null;
            const parts = sourceText.split(headerName);
            let section = parts[1];
            const nextHeaderIndex = section.indexOf("\n# ");
            if (nextHeaderIndex !== -1) {
                section = section.substring(0, nextHeaderIndex);
            }
            return section.trim();
        };

        // A. Extract "Meeting Notes/Agenda" -> Goes to "Last Meeting"
        lastMeetingContent = extractSection(content, "# Meeting Notes/Agenda") || "- Previous agenda was empty.";

        // B. Extract "Next Meeting" -> Goes to today's "Meeting Notes/Agenda"
        const extractedNext = extractSection(content, "# Next Meeting");
        if (extractedNext && extractedNext !== "-") {
            currentAgendaContent = extractedNext;
        }

        // C. Extract "Keep in Mind" -> Stays in "Keep in Mind"
        keepInMindContent = extractSection(content, "# Keep in Mind") || "";
    }

    // Store variables for output
    tp.user_lastMeetingHeader = lastMeetingHeader;
    tp.user_lastMeetingContent = lastMeetingContent;
    tp.user_agenda = currentAgendaContent;
    tp.user_keepInMind = keepInMindContent;

} catch (error) {
    tp.user_lastMeetingHeader = "# Last Meeting (Error)";
    tp.user_lastMeetingContent = "Error processing template: " + error.message;
}
%><%* tR += tp.user_lastMeetingHeader %>
<%* tR += tp.user_lastMeetingContent %>

# Meeting Notes/Agenda
<%* tR += tp.user_agenda || "- " %>

# Next Meeting
- 

# Keep in Mind
<%* tR += tp.user_keepInMind || "" %>