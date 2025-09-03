# pat-2-subtask-2
#include<iostream>
#include<string>
#include<cctype>
#include<map>

using namespace std;
// Function to convert a character to Morse code
string charToMorse(char c) {
static const map<char, string> morseCodeMap = {
{'A', ".-"}, {'B', "-..."}, {'C', "-.-."}, {'D', "-.."}, {'E', "."},
{'F', "..-."}, {'G', "--."}, {'H', "...."}, {'I', ".."}, {'J', ".---"},
{'K', "-.-"}, {'L', ".-.."}, {'M', "--"}, {'N', "-."}, {'O', "---"},
{'P', ".--."}, {'Q', "--.-"}, {'R', ".-."}, {'S', "..."}, {'T', "-"},
{'U', "..-"}, {'V', "...-"}, {'W', ".--"}, {'X', "-..-"}, {'Y', "-.--"},
{'Z', "--.."}
};
auto it = morseCodeMap.find(c);
c = toupper(c);
auto it = morseCodeMap.find(c);
if (it != morseCodeMap.end()) {
return it->second;
}
return ""; // Return empty string for non-alphabetic characters
//Function to convert Morse code string to visual representation with dots and dashes
}

string morseToVisual(const string& morse) {
string visual;
for (char c : morse) {
if (c == '.') {
visual += static_cast<char>(46); // Dot character
} else if (c == '-') {
visual += static_cast<char>(45); // Dash character
}
}
return visual;
}

int main() {
string message;

cout << "Enter a message in English (A-Z characters only): ";
getline(cin, message);

string fullMorseCode;

// Process each character in the message
for (char c : message) {
if (isalpha(c)) {
string morse = charToMorse(c);
string visualMorse = morseToVisual(morse);

// Output the letter and its Morse code representation
cout << static_cast<char>(toupper(c)) << ": " << visualMorse << endl;

// Build the full Morse code message
if (!fullMorseCode.empty()) {
fullMorseCode += " "; // Three spaces between letters
}
fullMorseCode += visualMorse;
}
}

// Output the full Morse code message
cout << "Full Morse Code Message: " << fullMorseCode << endl;

return 0;
