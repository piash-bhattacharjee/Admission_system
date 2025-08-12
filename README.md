import javax.swing.*;
import java.awt.*;

public class AdmissionSystemFull {

    public static void main(String[] args) {
        // Set system native look and feel for professional appearance
        try {
            UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
        } catch (Exception e) {
            // ignore and continue with default look and feel
        }

        SwingUtilities.invokeLater(() -> new AdmissionSystemFull().showEligibilityFrame());
    }

    // === Helper: Load Logo ===
    private JLabel getUniversityLogoLabel() {
        ImageIcon icon = new ImageIcon("image/logo.png"); // your logo file in same folder
        Image scaledImage = icon.getImage().getScaledInstance(100, 100, Image.SCALE_SMOOTH);
        JLabel label = new JLabel(new ImageIcon(scaledImage));
        label.setPreferredSize(new Dimension(120, 120)); // a bit more space for margin
        label.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));
        return label;
    }

    // === Helper: Load Varsity Picture ===
    private JLabel getVarsityPictureLabel() {
        ImageIcon icon = new ImageIcon("image/varsity.png"); // your varsity picture file
        Image scaledImage = icon.getImage().getScaledInstance(400, 300, Image.SCALE_SMOOTH);
        JLabel label = new JLabel(new ImageIcon(scaledImage));
        label.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));
        return label;
    }

    private JTextField createTextField(int width, int height, int fontSize) {
        JTextField tf = new JTextField();
        tf.setPreferredSize(new Dimension(width, height));
        tf.setFont(new Font("SansSerif", Font.PLAIN, fontSize));
        return tf;
    }

    private void addComponent(JPanel panel, GridBagConstraints gbc, Component comp, int x, int y, int width, int anchor) {
        gbc.gridx = x;
        gbc.gridy = y;
        gbc.gridwidth = width;
        gbc.anchor = anchor;
        panel.add(comp, gbc);
    }

    private void addFormRow(JPanel panel, GridBagConstraints gbc, int row, String labelText, Component field, Color labelColor) {
        JLabel label = new JLabel(labelText);
        label.setFont(new Font("SansSerif", Font.BOLD, 14));
        label.setForeground(labelColor);
        gbc.gridwidth = 1;
        gbc.gridx = 0;
        gbc.gridy = row;
        gbc.anchor = GridBagConstraints.WEST;
        panel.add(label, gbc);

        gbc.gridx = 1;
        gbc.anchor = GridBagConstraints.WEST;
        panel.add(field, gbc);
    }

    // === Part 1: Eligibility Check ===
    public void showEligibilityFrame() {
        JFrame frame = new JFrame("Admission Eligibility Check");
        frame.setSize(400, 400);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        // Background color: Light Blue
        Color bgColor = new Color(0xd0e7ff);
        Color textColor = new Color(0x003366);

        JPanel panel = new JPanel(new GridBagLayout());
        panel.setBackground(bgColor);

        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(10, 15, 10, 15);

        int row = 0;
        addComponent(panel, gbc, getUniversityLogoLabel(), 0, row++, 2, GridBagConstraints.CENTER);

        JLabel gpaLabel = new JLabel("Enter your GPA:");
        gpaLabel.setFont(new Font("SansSerif", Font.BOLD, 14));
        gpaLabel.setForeground(textColor);
        JTextField gpaField = createTextField(120, 35, 16);
        gpaField.setToolTipText("Enter GPA between 3.00 and 5.00");
        JButton checkButton = new JButton("Check Eligibility");
        checkButton.setFont(new Font("SansSerif", Font.BOLD, 14));
        JLabel resultLabel = new JLabel("", SwingConstants.CENTER);
        resultLabel.setFont(new Font("SansSerif", Font.BOLD, 14));
        resultLabel.setPreferredSize(new Dimension(300, 30)); // keep size stable

        checkButton.addActionListener(e -> {
            try {
                double gpa = Double.parseDouble(gpaField.getText());
                if (gpa >= 3.00 && gpa <= 5.00) {
                    resultLabel.setText("✅ Eligible! Opening admission form...");
                    resultLabel.setForeground(new Color(0, 128, 0)); // dark green
                    frame.dispose();
                    showFormFillFrame();
                } else {
                    resultLabel.setText("❌ Not eligible for admission.");
                    resultLabel.setForeground(Color.RED);
                }
            } catch (NumberFormatException ex) {
                resultLabel.setText("⚠ Enter a valid GPA.");
                resultLabel.setForeground(Color.RED);
            }
        });

        gbc.fill = GridBagConstraints.NONE;
        addComponent(panel, gbc, gpaLabel, 0, row, 1, GridBagConstraints.EAST);
        gbc.fill = GridBagConstraints.HORIZONTAL;
        addComponent(panel, gbc, gpaField, 1, row++, 1, GridBagConstraints.WEST);
        gbc.fill = GridBagConstraints.NONE;
        addComponent(panel, gbc, checkButton, 0, row++, 2, GridBagConstraints.CENTER);
        addComponent(panel, gbc, resultLabel, 0, row++, 2, GridBagConstraints.CENTER);

        frame.add(panel);
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
    }

    // === Part 2: Admission Form Fill-Up ===
    public void showFormFillFrame() {
        JFrame frame = new JFrame("Admission Form Fill-Up");
        frame.setSize(720, 720);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        // Background color: Light Green
        Color bgColor = new Color(0xd9f2d9);
        Color labelColor = new Color(0x005500);

        JPanel panel = new JPanel(new GridBagLayout());
        panel.setBackground(bgColor);

        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(8, 15, 8, 15);
        gbc.weightx = 1;
        gbc.fill = GridBagConstraints.HORIZONTAL;

        int row = 0;
        addComponent(panel, gbc, getUniversityLogoLabel(), 0, row++, 2, GridBagConstraints.CENTER);

        JTextField nameField = createTextField(400, 35, 16);
        nameField.setToolTipText("Enter your full name");
        JTextField fatherField = createTextField(400, 35, 16);
        fatherField.setToolTipText("Enter father's full name");
        JTextField motherField = createTextField(400, 35, 16);
        motherField.setToolTipText("Enter mother's full name");

        JTextField ageField = createTextField(100, 35, 16);
        ageField.setToolTipText("Enter your age in numbers");
        ageField.addKeyListener(new java.awt.event.KeyAdapter() {
            public void keyTyped(java.awt.event.KeyEvent evt) {
                char c = evt.getKeyChar();
                if (!Character.isDigit(c) && c != '\b') {
                    evt.consume();
                }
            }
        });

        JComboBox<String> genderBox = new JComboBox<>(new String[]{"Male", "Female", "Other"});
        genderBox.setPreferredSize(new Dimension(120, 35));
        genderBox.setToolTipText("Select your gender");

        JTextField dobField = createTextField(140, 35, 16);
        dobField.setToolTipText("Format: DD/MM/YYYY");
        dobField.addKeyListener(new java.awt.event.KeyAdapter() {
            public void keyTyped(java.awt.event.KeyEvent evt) {
                char c = evt.getKeyChar();
                if (!Character.isDigit(c) && c != '/' && c != '\b') {
                    evt.consume();
                }
            }
        });

        JTextField emailField = createTextField(400, 35, 16);
        emailField.setToolTipText("Enter your email address");
        JTextField phoneField = createTextField(200, 35, 16);
        phoneField.setToolTipText("Enter digits only, min 8 digits");
        phoneField.addKeyListener(new java.awt.event.KeyAdapter() {
            public void keyTyped(java.awt.event.KeyEvent evt) {
                char c = evt.getKeyChar();
                if (!Character.isDigit(c) && c != '\b') {
                    evt.consume();
                }
            }
        });

        JTextField addressField = createTextField(400, 35, 16);
        addressField.setToolTipText("Enter your present address");
        JTextField prevSchoolField = createTextField(400, 35, 16);
        prevSchoolField.setToolTipText("Enter your previous school or college");
        JTextField courseField = createTextField(400, 35, 16);
        courseField.setToolTipText("Enter desired course name");

        JButton submitButton = new JButton("Submit Form");
        submitButton.setFont(new Font("SansSerif", Font.BOLD, 16));
        JLabel resultLabel = new JLabel("", SwingConstants.CENTER);
        resultLabel.setFont(new Font("SansSerif", Font.BOLD, 14));
        resultLabel.setPreferredSize(new Dimension(600, 30));

        addFormRow(panel, gbc, row++, "Name:", nameField, labelColor);
        addFormRow(panel, gbc, row++, "Father's Name:", fatherField, labelColor);
        addFormRow(panel, gbc, row++, "Mother's Name:", motherField, labelColor);
        addFormRow(panel, gbc, row++, "Age:", ageField, labelColor);
        addFormRow(panel, gbc, row++, "Gender:", genderBox, labelColor);
        addFormRow(panel, gbc, row++, "Date of Birth (DD/MM/YYYY):", dobField, labelColor);
        addFormRow(panel, gbc, row++, "Email:", emailField, labelColor);
        addFormRow(panel, gbc, row++, "Phone Number:", phoneField, labelColor);
        addFormRow(panel, gbc, row++, "Address:", addressField, labelColor);
        addFormRow(panel, gbc, row++, "Previous School/College:", prevSchoolField, labelColor);
        addFormRow(panel, gbc, row++, "Desired Course:", courseField, labelColor);

        gbc.gridwidth = 2;
        addComponent(panel, gbc, submitButton, 0, row++, 2, GridBagConstraints.CENTER);
        addComponent(panel, gbc, resultLabel, 0, row++, 2, GridBagConstraints.CENTER);

        submitButton.addActionListener(e -> {
            if (nameField.getText().trim().isEmpty() || fatherField.getText().trim().isEmpty() ||
                motherField.getText().trim().isEmpty() || ageField.getText().trim().isEmpty() ||
                emailField.getText().trim().isEmpty() || phoneField.getText().trim().isEmpty() ||
                addressField.getText().trim().isEmpty() || prevSchoolField.getText().trim().isEmpty() ||
                courseField.getText().trim().isEmpty() || dobField.getText().trim().isEmpty()) {
                resultLabel.setText("⚠ Fill out all fields.");
                resultLabel.setForeground(Color.RED);
                return;
            }
            try {
                int age = Integer.parseInt(ageField.getText().trim());
                if (!dobField.getText().matches("\\d{2}/\\d{2}/\\d{4}")) {
                    resultLabel.setText("⚠ DOB must be in DD/MM/YYYY format.");
                    resultLabel.setForeground(Color.RED);
                    return;
                }
                if (phoneField.getText().trim().length() < 8) {
                    resultLabel.setText("⚠ Phone number must be at least 8 digits.");
                    resultLabel.setForeground(Color.RED);
                    return;
                }
                // Simple email format check
                String email = emailField.getText().trim();
                if (!email.matches("^\\S+@\\S+\\.\\S+$")) {
                    resultLabel.setText("⚠ Enter a valid email address.");
                    resultLabel.setForeground(Color.RED);
                    return;
                }

                resultLabel.setText("✅ Form submitted.");
                resultLabel.setForeground(new Color(0, 128, 0)); // dark green
                frame.dispose();
                showDocumentSubmissionFrame();
            } catch (NumberFormatException ex) {
                resultLabel.setText("⚠ Age must be a number.");
                resultLabel.setForeground(Color.RED);
            }
        });

        frame.add(new JScrollPane(panel));
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
    }

    // === Part 3: Document Submission ===
    public void showDocumentSubmissionFrame() {
        JFrame frame = new JFrame("Document Submission");
        frame.setSize(500, 500);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        // Background color: Light Yellow
        Color bgColor = new Color(0xfff8d1);
        Color labelColor = new Color(0x665500);

        JPanel panel = new JPanel(new GridBagLayout());
        panel.setBackground(bgColor);

        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(10, 15, 10, 15);
        gbc.fill = GridBagConstraints.HORIZONTAL;

        int row = 0;
        addComponent(panel, gbc, getUniversityLogoLabel(), 0, row++, 2, GridBagConstraints.CENTER);

        JTextField photoField = createTextField(150, 35, 14);
        photoField.setToolTipText("Type 'yes' if photo submitted");
        JTextField admitCardField = createTextField(150, 35, 14);
        admitCardField.setToolTipText("Type 'yes' if admit card submitted");
        JTextField marksheetField = createTextField(150, 35, 14);
        marksheetField.setToolTipText("Type 'yes' if marksheet submitted");

        JButton submitButton = new JButton("Submit Documents");
        submitButton.setFont(new Font("SansSerif", Font.BOLD, 14));
        JLabel resultLabel = new JLabel("", SwingConstants.CENTER);
        resultLabel.setFont(new Font("SansSerif", Font.BOLD, 14));
        resultLabel.setPreferredSize(new Dimension(400, 30));

        addFormRow(panel, gbc, row++, "Submit Photo (yes/no):", photoField, labelColor);
        addFormRow(panel, gbc, row++, "Submit Admit Card (yes/no):", admitCardField, labelColor);
        addFormRow(panel, gbc, row++, "Submit Marksheet (yes/no):", marksheetField, labelColor);

        gbc.gridwidth = 2;
        addComponent(panel, gbc, submitButton, 0, row++, 2, GridBagConstraints.CENTER);
        addComponent(panel, gbc, resultLabel, 0, row++, 2, GridBagConstraints.CENTER);

        submitButton.addActionListener(e -> {
            if (photoField.getText().trim().equalsIgnoreCase("yes") &&
                admitCardField.getText().trim().equalsIgnoreCase("yes") &&
                marksheetField.getText().trim().equalsIgnoreCase("yes")) {
                resultLabel.setText("✅ Documents submitted.");
                resultLabel.setForeground(new Color(0, 128, 0));
                frame.dispose();
                showPaymentFrame();
            } else {
                resultLabel.setText("❌ All documents must be submitted.");
                resultLabel.setForeground(Color.RED);
            }
        });

        frame.add(panel);
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
    }

    // === Part 4: Payment Verification ===
    public void showPaymentFrame() {
        JFrame frame = new JFrame("Payment Section");
        frame.setSize(400, 400);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        // Background color: Light Coral
        Color bgColor = new Color(0xffd9d9);
        Color labelColor = new Color(0x660000);

        JPanel panel = new JPanel(new GridBagLayout());
        panel.setBackground(bgColor);

        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(10, 15, 10, 15);
        gbc.fill = GridBagConstraints.HORIZONTAL;

        int row = 0;
        addComponent(panel, gbc, getUniversityLogoLabel(), 0, row++, 2, GridBagConstraints.CENTER);

        JTextField tuitionField = createTextField(150, 35, 14);
        tuitionField.setToolTipText("Enter tuition fee amount (tk)");
        JTextField semesterField = createTextField(150, 35, 14);
        semesterField.setToolTipText("Enter semester fee amount (tk)");

        JButton payButton = new JButton("Pay & Complete Admission");
        payButton.setFont(new Font("SansSerif", Font.BOLD, 14));
        JLabel resultLabel = new JLabel("", SwingConstants.CENTER);
        resultLabel.setFont(new Font("SansSerif", Font.BOLD, 14));
        resultLabel.setPreferredSize(new Dimension(350, 30));

        addFormRow(panel, gbc, row++, "Enter Tuition Fee (tk):", tuitionField, labelColor);
        addFormRow(panel, gbc, row++, "Enter Semester Fee (tk):", semesterField, labelColor);

        gbc.gridwidth = 2;
        addComponent(panel, gbc, payButton, 0, row++, 2, GridBagConstraints.CENTER);
        addComponent(panel, gbc, resultLabel, 0, row++, 2, GridBagConstraints.CENTER);

        payButton.addActionListener(e -> {
            try {
                int tuition = Integer.parseInt(tuitionField.getText().trim());
                int semester = Integer.parseInt(semesterField.getText().trim());
                if (tuition == 20000 && semester == 10000) {
                    resultLabel.setText("🎉 Welcome to Metropolitan University!");
                    resultLabel.setForeground(new Color(0, 128, 0));
                    frame.dispose();
                    showWelcomeFrame();
                } else {
                    resultLabel.setText("❌ Payment amounts are incorrect.");
                    resultLabel.setForeground(Color.RED);
                }
            } catch (NumberFormatException ex) {
                resultLabel.setText("⚠ Enter valid numbers.");
                resultLabel.setForeground(Color.RED);
            }
        });

        frame.add(panel);
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
    }

    // === Part 5: Welcome Frame with Varsity Picture ===
    public void showWelcomeFrame() {
        JFrame frame = new JFrame("Welcome");
        frame.setSize(600, 500);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        // Background color: Light Purple
        Color bgColor = new Color(0xeadcff);
        Color textColor = new Color(0x330066);

        JPanel panel = new JPanel(new BorderLayout());
        panel.setBackground(bgColor);

        JLabel varsityLabel = getVarsityPictureLabel();
        varsityLabel.setBorder(BorderFactory.createEmptyBorder(20, 20, 20, 20));
        panel.add(varsityLabel, BorderLayout.CENTER);

        JLabel welcomeLabel = new JLabel("Welcome to Metropolitan University", SwingConstants.CENTER);
        welcomeLabel.setFont(new Font("Serif", Font.BOLD, 26));
        welcomeLabel.setForeground(textColor);
        welcomeLabel.setBorder(BorderFactory.createEmptyBorder(30, 0, 30, 0));

        panel.add(welcomeLabel, BorderLayout.SOUTH);

        frame.add(panel);
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
    }
}
