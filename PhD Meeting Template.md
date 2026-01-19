---
tags:
  - meeting-note
  - phd
date: <% tp.date.now("YYYY-MM-DD") %>
---
# Last Meeting
<%*
try {
    // --- 1. RENAME AND MOVE FILE ---
    const folderPath = "Meeting Notes/PhD Meetings";
    const newName = tp.date.now("YYYY-MM-DD");
    
    // Move if not already named correctly
    if (tp.file.title !== newName) {
        await tp.file.move(`${folderPath}/${newName}`);
    }

    // --- 2. FIND PREVIOUS NOTE ---
    const files = app.vault.getMarkdownFiles().filter(file => {
        return file.parent.path === folderPath;
    });

    const sortedFiles = files.sort((a, b) => {
        return b.basename.localeCompare(a.basename);
    });

    // Filter out the current file (which we just renamed)
    const currentTitle = newName; 
    const previousFiles = sortedFiles.filter(f => f.basename !== currentTitle);
    const lastFile = previousFiles[0];

    // Variables to hold the extracted text
    let agendaContent = "- No previous meeting notes found.";
    let keepInMindContent = ""; // Default empty

    if (lastFile) {
        // Read the content of the last file
        const content = await app.vault.read(lastFile);

        // --- 3. HELPER FUNCTION TO EXTRACT SECTIONS ---
        // This function cuts out text between a specific header and the next header
        const extractSection = (sourceText, headerName) => {
            if (!sourceText.includes(headerName)) return null;
            
            const parts = sourceText.split(headerName);
            let section = parts[1];
            
            // Stop at the next header (newline followed by # and space)
            const nextHeaderIndex = section.indexOf("\n# ");
            if (nextHeaderIndex !== -1) {
                section = section.substring(0, nextHeaderIndex);
            }
            return section.trim();
        };

        // A. Extract "Meeting Notes/Agenda"
        const extractedAgenda = extractSection(content, "# Meeting Notes/Agenda");
        if (extractedAgenda) {
            agendaContent = extractedAgenda;
        } else {
             agendaContent = `- Previous note found ([[${lastFile.basename}]]), but the Agenda section was empty or missing.`;
        }

        // B. Extract "Keep in Mind"
        const extractedKeep = extractSection(content, "# Keep in Mind");
        if (extractedKeep) {
            keepInMindContent = extractedKeep;
        }
    }

    // --- 4. OUTPUT FIRST SECTION (Agenda) ---
    // This outputs the agenda right here where the cursor is
    tR += agendaContent;
    
    // We save the 'Keep in Mind' content into a global variable so we can use it later
    // We attach it to 'tp' temporarily to pass it to the next block
    tp.user_keepInMind = keepInMindContent;

} catch (error) {
    tR += "Error processing template: " + error.message;
}
%>

# Meeting Notes/Agenda
- 

# Next Meeting
- 

# Keep in Mind
<%* // --- 5. OUTPUT SECOND SECTION (Keep in Mind) ---
// We retrieve the variable we saved in the top block
if (tp.user_keepInMind) {
    tR += tp.user_keepInMind;
} 
%>