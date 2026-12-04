import java.util.*;

/*
 * AI Disease Detection with Emoji Sentiment Analysis
 *
 * EDUCATIONAL PROJECT ONLY
 * This program matches user-entered symptoms against a
 * predefined symptom database. It does NOT provide a
 * medical diagnosis.
 */

public class AIDiseaseDetection {

    // Disease class
    static class Disease {
        String name;
        String emoji;
        Set<String> symptoms;

        Disease(String name, String emoji, String... symptoms) {
            this.name = name;
            this.emoji = emoji;
            this.symptoms = new HashSet<>(Arrays.asList(symptoms));
        }
    }

    // Result class
    static class Result {
        Disease disease;
        int matchedSymptoms;
        double percentage;

        Result(Disease disease, int matchedSymptoms, double percentage) {
            this.disease = disease;
            this.matchedSymptoms = matchedSymptoms;
            this.percentage = percentage;
        }
    }

    // Disease database
    static List<Disease> diseaseDatabase = new ArrayList<>();

    // Create disease database
    public static void createDatabase() {

        diseaseDatabase.add(new Disease(
                "Common Cold", "🤧",
                "sneezing", "cough", "cold", "runny nose",
                "sore throat", "congestion"
        ));

        diseaseDatabase.add(new Disease(
                "Influenza (Flu)", "🤒",
                "fever", "cough", "body pain", "fatigue",
                "headache", "chills", "sore throat"
        ));

        diseaseDatabase.add(new Disease(
                "Migraine", "🤕",
                "headache", "nausea", "vomiting",
                "sensitivity to light", "sensitivity to sound"
        ));

        diseaseDatabase.add(new Disease(
                "Gastritis", "🤢",
                "stomach pain", "nausea", "vomiting",
                "bloating", "indigestion"
        ));

        diseaseDatabase.add(new Disease(
                "Food Poisoning", "🤢",
                "vomiting", "diarrhea", "stomach pain",
                "fever", "nausea"
        ));

        diseaseDatabase.add(new Disease(
                "Allergic Rhinitis", "🤧",
                "sneezing", "runny nose", "itchy eyes",
                "watery eyes", "nasal congestion"
        ));

        diseaseDatabase.add(new Disease(
                "Asthma", "😮‍💨",
                "shortness of breath", "wheezing",
                "chest tightness", "cough"
        ));

        diseaseDatabase.add(new Disease(
                "Pneumonia", "🫁",
                "fever", "cough", "shortness of breath",
                "chest pain", "fatigue", "chills"
        ));

        diseaseDatabase.add(new Disease(
                "Bronchitis", "😷",
                "cough", "mucus", "fatigue",
                "chest discomfort", "shortness of breath"
        ));

        diseaseDatabase.add(new Disease(
                "Sinusitis", "🤧",
                "facial pain", "headache", "runny nose",
                "nasal congestion", "cough"
        ));

        diseaseDatabase.add(new Disease(
                "Tonsillitis", "😷",
                "sore throat", "fever", "swollen tonsils",
                "difficulty swallowing", "headache"
        ));

        diseaseDatabase.add(new Disease(
                "Strep Throat", "😷",
                "sore throat", "fever",
                "difficulty swallowing", "swollen lymph nodes"
        ));

        diseaseDatabase.add(new Disease(
                "COVID-19", "😷",
                "fever", "cough", "fatigue",
                "sore throat", "loss of taste",
                "loss of smell", "shortness of breath"
        ));

        diseaseDatabase.add(new Disease(
                "Type 2 Diabetes", "🩸",
                "frequent urination", "increased thirst",
                "fatigue", "blurred vision",
                "increased hunger"
        ));

        diseaseDatabase.add(new Disease(
                "Hypertension", "❤️",
                "headache", "dizziness",
                "blurred vision", "fatigue"
        ));

        diseaseDatabase.add(new Disease(
                "Anemia", "🩸",
                "fatigue", "weakness", "dizziness",
                "pale skin", "shortness of breath"
        ));

        diseaseDatabase.add(new Disease(
                "Dehydration", "💧",
                "thirst", "dry mouth", "dizziness",
                "fatigue", "dark urine"
        ));

        diseaseDatabase.add(new Disease(
                "Urinary Tract Infection", "🚽",
                "frequent urination", "painful urination",
                "burning urination", "lower abdominal pain",
                "fever"
        ));

        diseaseDatabase.add(new Disease(
                "Kidney Stone", "🫘",
                "severe side pain", "back pain",
                "painful urination", "nausea",
                "vomiting"
        ));

        diseaseDatabase.add(new Disease(
                "Arthritis", "🦴",
                "joint pain", "joint swelling",
                "stiffness", "limited movement"
        ));

        diseaseDatabase.add(new Disease(
                "Muscle Strain", "💪",
                "muscle pain", "swelling",
                "tenderness", "limited movement"
        ));

        diseaseDatabase.add(new Disease(
                "Dermatitis", "🧴",
                "skin rash", "itching",
                "redness", "dry skin"
        ));

        diseaseDatabase.add(new Disease(
                "Chickenpox", "🩹",
                "fever", "itching",
                "skin rash", "blisters",
                "fatigue"
        ));

        diseaseDatabase.add(new Disease(
                "Dengue", "🦟",
                "high fever", "severe headache",
                "body pain", "joint pain",
                "nausea", "rash"
        ));

        diseaseDatabase.add(new Disease(
                "Malaria", "🦟",
                "fever", "chills",
                "sweating", "headache",
                "body pain", "nausea"
        ));

        diseaseDatabase.add(new Disease(
                "Typhoid", "🌡️",
                "fever", "weakness",
                "stomach pain", "headache",
                "diarrhea", "loss of appetite"
        ));

        diseaseDatabase.add(new Disease(
                "Conjunctivitis", "👁️",
                "red eyes", "itchy eyes",
                "watery eyes", "eye discharge"
        ));

        diseaseDatabase.add(new Disease(
                "GERD", "🔥",
                "heartburn", "acid reflux",
                "chest discomfort", "regurgitation"
        ));

        diseaseDatabase.add(new Disease(
                "Irritable Bowel Syndrome", "🩺",
                "stomach pain", "bloating",
                "diarrhea", "constipation"
        ));

        diseaseDatabase.add(new Disease(
                "Hypothyroidism", "🦋",
                "fatigue", "weight gain",
                "cold sensitivity", "dry skin",
                "constipation"
        ));

        diseaseDatabase.add(new Disease(
                "Hyperthyroidism", "🦋",
                "weight loss", "rapid heartbeat",
                "sweating", "anxiety",
                "trembling"
        ));
    }

    // Clean symptom text
    static String clean(String text) {
        return text.toLowerCase()
                .replace(",", " ")
                .replace(".", " ")
                .replace(";", " ")
                .trim();
    }

    // Convert user input into individual symptoms
    static Set<String> extractSymptoms(String input) {

        Set<String> userSymptoms = new HashSet<>();

        input = clean(input);

        for (Disease disease : diseaseDatabase) {

            for (String symptom : disease.symptoms) {

                if (input.contains(symptom.toLowerCase())) {
                    userSymptoms.add(symptom);
                }
            }
        }

        return userSymptoms;
    }

    // Find matching diseases
    static List<Result> detectDiseases(Set<String> userSymptoms) {

        List<Result> results = new ArrayList<>();

        if (userSymptoms.isEmpty()) {
            return results;
        }

        for (Disease disease : diseaseDatabase) {

            int matched = 0;

            for (String symptom : disease.symptoms) {

                if (userSymptoms.contains(symptom)) {
                    matched++;
                }
            }

            if (matched > 0) {

                double percentage =
                        ((double) matched / disease.symptoms.size()) * 100;

                results.add(
                        new Result(disease, matched, percentage)
                );
            }
        }

        // Sort highest match first
        results.sort((a, b) ->
                Double.compare(b.percentage, a.percentage));

        return results;
    }

    // Sentiment analysis
    static String sentimentAnalysis(String text) {

        text = text.toLowerCase();

        String[] positiveWords = {
                "good",
                "better",
                "happy",
                "fine",
                "well",
                "healthy",
                "comfortable",
                "okay",
                "improving"
        };

        String[] negativeWords = {
                "bad",
                "pain",
                "sad",
                "weak",
                "worried",
                "tired",
                "severe",
                "uncomfortable",
                "terrible",
                "suffering"
        };

        int positiveScore = 0;
        int negativeScore = 0;

        for (String word : positiveWords) {

            if (text.contains(word)) {
                positiveScore++;
            }
        }

        for (String word : negativeWords) {

            if (text.contains(word)) {
                negativeScore++;
            }
        }

        if (positiveScore > negativeScore) {
            return "Positive 😊";
        }

        if (negativeScore > positiveScore) {
            return "Negative 😟";
        }

        return "Neutral 😐";
    }

    // Display results
    static void displayResults(List<Result> results) {

        System.out.println();
        System.out.println("========================================");
        System.out.println("           🩺 ANALYSIS RESULT");
        System.out.println("========================================");

        if (results.isEmpty()) {

            System.out.println("❓ No matching condition found.");
            System.out.println();
            System.out.println("Please consult a qualified healthcare");
            System.out.println("professional for persistent symptoms.");

            return;
        }

        int limit = Math.min(results.size(), 5);

        for (int i = 0; i < limit; i++) {

            Result result = results.get(i);

            System.out.printf(
                    "%d. %s %s%n",
                    i + 1,
                    result.disease.name,
                    result.disease.emoji
            );

            System.out.printf(
                    "   Matched symptoms: %d%n",
                    result.matchedSymptoms
            );

            System.out.printf(
                    "   Match percentage: %.1f%%%n",
                    result.percentage
            );

            System.out.println();
        }

        System.out.println("----------------------------------------");
        System.out.println("⚠️ Educational symptom matching only.");
        System.out.println("It is NOT a medical diagnosis.");
        System.out.println("For medical concerns, consult a");
        System.out.println("qualified healthcare professional.");
        System.out.println("========================================");
    }

    // Main method
    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        createDatabase();

        System.out.println("========================================");
        System.out.println(" 🏥 AI DISEASE DETECTION SYSTEM");
        System.out.println("========================================");

        System.out.println();
        System.out.println("This is an educational project.");
        System.out.println("Enter symptoms separated by spaces.");
        System.out.println();

        // Symptoms
        System.out.print("Enter your symptoms: ");
        String symptoms = scanner.nextLine();

        // Patient feeling
        System.out.print("Describe how you are feeling: ");
        String patientMessage = scanner.nextLine();

        // Extract symptoms
        Set<String> userSymptoms =
                extractSymptoms(symptoms);

        // Detect possible conditions
        List<Result> results =
                detectDiseases(userSymptoms);

        // Sentiment
        String sentiment =
                sentimentAnalysis(patientMessage);

        // Display results
        displayResults(results);

        System.out.println();
        System.out.println("💬 Patient Sentiment: " + sentiment);

        System.out.println();
        System.out.println("========================================");
        System.out.println("              END OF PROGRAM");
        System.out.println("========================================");

        scanner.close();
    }
}