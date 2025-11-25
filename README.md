import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.io.File;
import java.util.ArrayList;
import javax.sound.sampled.*;

public class MusicPlayer {

    static JFrame frame;
    static JPanel mainPanel;
    static CardLayout cardLayout;

    static ArrayList<String> songList = new ArrayList<>();
    static File currentSong = null;
    static Clip clip;

    public static void main(String[] args) {

        frame = new JFrame("Music Player");
        frame.setSize(600, 500);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setLocationRelativeTo(null);

        cardLayout = new CardLayout();
        mainPanel = new JPanel(cardLayout);

        mainPanel.add(loginPage(), "login");
        mainPanel.add(homePage(), "home");

        frame.add(mainPanel);
        frame.setVisible(true);

        cardLayout.show(mainPanel, "login");
    }

    static JPanel loginPage() {
        JPanel panel = new JPanel();
        panel.setLayout(null);
        panel.setBackground(Color.DARK_GRAY);

        JLabel label = new JLabel("Login");
        label.setBounds(250, 50, 100, 30);
        label.setForeground(Color.WHITE);
        panel.add(label);

        JLabel userLabel = new JLabel("Username:");
        userLabel.setBounds(100, 150, 100, 30);
        userLabel.setForeground(Color.WHITE);
        panel.add(userLabel);

        JTextField username = new JTextField();
        username.setBounds(200, 150, 200, 30);
        panel.add(username);

        JButton loginBtn = new JButton("Login");
        loginBtn.setBounds(200, 200, 100, 30);
        panel.add(loginBtn);

        loginBtn.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (!username.getText().equals("")) {
                    cardLayout.show(mainPanel, "home");
                } else {
                    JOptionPane.showMessageDialog(frame, "Please enter username!");
                }
            }
        });

        return panel;
    }

    static JPanel homePage() {
        JPanel panel = new JPanel();
        panel.setLayout(null);
        panel.setBackground(Color.BLACK);

        JLabel label = new JLabel("Music Player");
        label.setBounds(200, 20, 200, 30);
        label.setForeground(Color.WHITE);
        panel.add(label);

        JLabel selected = new JLabel("Selected: None");
        selected.setBounds(50, 70, 500, 20);
        selected.setForeground(Color.WHITE);
        panel.add(selected);

        JButton selectBtn = new JButton("Select Song");
        selectBtn.setBounds(50, 100, 120, 30);
        panel.add(selectBtn);

        JButton playBtn = new JButton("Play");
        playBtn.setBounds(200, 100, 80, 30);
        panel.add(playBtn);

        JButton pauseBtn = new JButton("Pause");
        pauseBtn.setBounds(300, 100, 80, 30);
        panel.add(pauseBtn);

        JButton shareBtn = new JButton("Share");
        shareBtn.setBounds(400, 100, 80, 30);
        panel.add(shareBtn);

        DefaultListModel<String> listModel = new DefaultListModel<>();
        JList<String> songListUI = new JList<>(listModel);
        songListUI.setBounds(50, 150, 200, 200);
        JScrollPane scroll = new JScrollPane(songListUI);
        scroll.setBounds(50, 150, 200, 200);
        panel.add(scroll);

        JSlider volume = new JSlider(0, 100, 70);
        volume.setBounds(300, 150, 200, 50);
        panel.add(volume);

        selectBtn.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                JFileChooser chooser = new JFileChooser();
                int result = chooser.showOpenDialog(null);
                if (result == JFileChooser.APPROVE_OPTION) {
                    currentSong = chooser.getSelectedFile();
                    selected.setText("Selected: " + currentSong.getName());
                }
            }
        });

        shareBtn.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (currentSong != null) {
                    songList.add(currentSong.getName());
                    listModel.addElement(currentSong.getName());
                    JOptionPane.showMessageDialog(frame, "Song Shared: " + currentSong.getName());
                } else {
                    JOptionPane.showMessageDialog(frame, "Select a song first!");
                }
            }
        });

        playBtn.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (currentSong != null) {
                    try {
                        if (clip != null && clip.isRunning()) clip.stop();
                        AudioInputStream audioStream = AudioSystem.getAudioInputStream(currentSong);
                        clip = AudioSystem.getClip();
                        clip.open(audioStream);
                        setVolume(volume.getValue());
                        clip.start();
                    } catch (Exception ex) {
                        JOptionPane.showMessageDialog(frame, "Cannot play this file. Use WAV format.");
                    }
                } else {
                    JOptionPane.showMessageDialog(frame, "Select a song first!");
                }
            }
        });

        pauseBtn.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (clip != null && clip.isRunning()) {
                    clip.stop();
                }
            }
        });

        volume.addChangeListener(e -> setVolume(volume.getValue()));

        return panel;
    }

    static void setVolume(int value) {
        if (clip != null) {
            FloatControl gainControl = (FloatControl) clip.getControl(FloatControl.Type.MASTER_GAIN);
            float range = gainControl.getMaximum() - gainControl.getMinimum();
            float gain = (range * value / 100f) + gainControl.getMinimum();
            gainControl.setValue(gain);
        }
    }
}
