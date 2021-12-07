---
date updated: '2021-10-04T14:26:44+02:00'

---

# Set MySQL timezone

```sql
SET GLOBAL time_zone = '+1:00';
```

# Date and Time Formatting

## LocalDate to LocalDateTime

```java
LocalDate date = new LocalDate();
LocalDateTime dateTime = date.atStartOfDay();
```

## LocalDateTime to TimeStamp/DateTime

```java
LocalDateTime dateTime = new LocalDateTime();
TimeStamp timeStamp = TimeStamp.valueOf(dateTime);
```

## LocalDateTime to LocalDate

```java
LocalDateTime localDateTime = LocalDateTime.now();
LocalDate localDate = localDateTime.toLocalDate();
```

## LocalDate to sql/util date

```java
LocalDate date = new LocalDate();
Date sqlDate = Date.valueOf(date);
```

## Format LocalDateTime/LocalDate

```java
LocalDateTime now = LocalDateTime.now();
System.out.println("Before : " + now);
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
String formatDateTime = now.format(formatter);
System.out.println("After : " + formatDateTime);
```

# File Import

```java
private void readFileLineByLine() {
	FileChooser fileChooser = new FileChooser();
	File file = fileChooser.showOpenDialog(new Stage());
	FileReader freader;
	String line;
	try {
		freader = new FileReader(file);
		BufferedReader breader = new BufferedReader(freader);
		while ((line = breader.readLine()) != null) {
			System.out.println(line);
		}
		breader.close();
		freader.close();
	} catch (FileNotFoundException e) {
		e.printStackTrace();
	} catch (IOException e) {
		e.printStackTrace();
	}
}
```

# File Export

```java
private void writeContentToFile() {
	DirectoryChooser directoryChooser = new DirectoryChooser();
	File selectedDir = directoryChooser.showDialog(new Stage());
	String content = "content";
	if(selectedDir != null){		
		try {
			System.out.println(selectedDir.getAbsolutePath());
			FileWriter fwriter = new FileWriter(selectedDir.getAbsolutePath() + "\\\\test.txt");
			BufferedWriter bwriter = new BufferedWriter(fwriter);
			bwriter.write(content);
			bwriter.close();
			fwriter.close();
		} catch (IOException e) {
			e.printStackTrace();
		}			
	}
}
```

## Sort Arraylist of objects by property

```java
Collections.sort(personList, Comparator.comparing(Person::getLastName));
// group by
Comparator<Date> dateComparator = Comparator.comparing(Date::getName)
                                            .thenComparing(Date::getYear)
                                            .thenComparing(Date::getMonth);
```

# Database Connector

```java
public class Connector {
	public Connection con = null;
	final String URL = "jdbc:mysql://localhost:3306/gr_myprivatefinance";
	final String USERNAME = "myPrivateFinanceUser";
	final String PASSWORD = "1234";

	public void add() {
		try {
			con = DriverManager.getConnection(URL, USERNAME, PASSWORD);
		} catch (SQLException se) {
			se.printStackTrace();
		}
	}
}
```

# Prepared Statement

## Insert

```java
public int insertPayment(Payment pay) {
		ResultSet rs = null;
		int id = -1;
		PreparedStatement pstmt = null;
		try {
			c.add();
			pstmt = c.con.prepareStatement(
					"INSERT INTO gr_myprivatefinance.payment (description, date, amount, isIncome, idcategoryFk) VALUES (?,?,?,?,?)",
					Statement.RETURN_GENERATED_KEYS);
			pstmt.setString(1, pay.getDescription());
			pstmt.setTimestamp(2, pay.getDate());
			pstmt.setDouble(3, pay.getAmount());
			pstmt.setBoolean(4, pay.isIncome());
			pstmt.setInt(5, pay.getIdcategoryFk());
			id = pstmt.executeUpdate();
			rs = pstmt.getGeneratedKeys();
			if (rs.next()) {
				id = rs.getInt(1);
			}
			pstmt.close();
		} catch (SQLException e) {
			e.printStackTrace();
		} catch (NullPointerException e) {
			e.printStackTrace();
		}
		if (c.con != null) {
			try {
				c.con.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return id;
	}
```

## Select All

```java
public ArrayList<User> selectAllUsers() {
		ArrayList users = new ArrayList<User>();
		ResultSet rs = null;
		PreparedStatement pstmt = null;
		try {
			c.add();
			pstmt = c.con.prepareStatement("SELECT idUser, firstName, lastName, email, birthDate, username, password FROM myprivatefinance.user");
			rs = pstmt.executeQuery();
			while(rs.next()){
				User user = new User();
				user.setIdUser(rs.getInt(1));
				user.setFirstName(rs.getString(2));
				user.setLastName(rs.getString(3));
				user.setEmail(rs.getString(4));
				user.setBirthDate(rs.getTimestamp(5).toLocalDateTime());
				user.setUsername(rs.getString(6));
				user.setPassword(rs.getString(7));
				users.add(user);
			}
			pstmt.close();
			if(c.con != null){
				c.con.close();
			}
		} catch (SQLException e) {
			e.printStackTrace();
		}
		return users;
	}
```

## Delete

DELETE FROM database.table WHERE id = 1;

## Update

UPDATE database.table SET col1 = ?, col2 = ? WHERE id = 1;

# JavaFx

## Basic Setup

This is just the basic setup to be able to show a window. To be able to use JavaFx you also need to add the exclusion rule.

```java
public class MainApp extends Application {
	****public static void main(String[] args) {
		launch(args);
	}

	@Override
	public void start(Stage primaryStage) throws Exception {
		primaryStage.setTitle("Ict Skills");
		showDashboard(primaryStage);
	}
	
	private void showDashboard(Stage primaryStage) {
		try {
			FXMLLoader loader = new FXMLLoader();
			loader.setLocation(MainApp.class.getResource("view/Dashboard.fxml"));
			loader.setController(new DashboardController(primaryStage));
	
			Parent layout = loader.load();
			primaryStage.setScene(new Scene(layout));
			primaryStage.show();
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
}
```

## Number only input

```java
@FXML
void checkOnlyNumber(KeyEvent event) {
	if (event.getText().matches("\\\\D")) {
		numberInput.setText(numberInput.getText().substring(0, numberInput.getText().length() - 1));
	}
}
```

## File Chooser

```java
FileChooser fileChooser = new FileChooser();
File file = fileChooser.showOpenDialog(new Stage());
```

## Directory Chooser

```java
DirectoryChooser dirChooser = new DirectoryChooser();
File selectedDir = dirChooser.showDialog(new Stage());
if (selectedDir != null) {
	String path = selectedDir.getAbsolutePath();

```

## Fieldset

Use TitledPane with setCollapsible(false).

## Grouped Radio button

```java
final ToggleGroup group = new ToggleGroup();

RadioButton rb1 = new RadioButton("Home");
rb1.setToggleGroup(group);
rb1.setSelected(true);

RadioButton rb2 = new RadioButton("Calendar");
rb2.setToggleGroup(group);
 
RadioButton rb3 = new RadioButton("Contacts");
rb3.setToggleGroup(group);
```

## List

Make the ListView of type String.

```java
data = FXCollections.observableArrayList(stringArraylist);
list.setItems(data);
```

## Table

```java
private void initTable() {
		idCol.setCellValueFactory(new PropertyValueFactory<Payment, Integer>("idpayment"));
		categoryCol.setCellValueFactory(new PropertyValueFactory<Payment, String>("categoryName"));
		descriptionCol.setCellValueFactory(new PropertyValueFactory<Payment, String>("description"));
		dateCol.setCellValueFactory(new PropertyValueFactory<Payment, Date>("date"));
		amountCol.setCellValueFactory(new PropertyValueFactory<Payment, Double>("amount"));
		loadTableData();
	}

	private void loadTableData() {
		data = FXCollections.observableArrayList(payments);
		dashboardTable.setItems(data);
	}
```

### Add Button to Tablecell

```java
private void addButtonsToTable() {
		Callback<TableColumn<Person, Void>, TableCell<Person, Void>> cellFactory = new Callback<TableColumn<Person, Void>, TableCell<Person, Void>>() {
			@Override
			public TableCell<Person, Void> call(final TableColumn<Person, Void> param) {
				final TableCell<Person, Void> cell = new TableCell<Person, Void>() {

					private final Button btn = new Button("Accept");

					{
						btn.setOnAction((ActionEvent event) -> {
							Person person = personTable.getItems().get(getIndex());
							outputLabel.setText(person.getFirstName() + " " + person.getLastName() +" was accepted!");
						});
					}

					@Override
					public void updateItem(Void item, boolean empty) {
						super.updateItem(item, empty);
						if (empty) {
							setGraphic(null);
						} else {
							setGraphic(btn);
						}
					}
				};
				return cell;
			}
		};

		actionCol.setCellFactory(cellFactory);
	}
```

## Pagination

```java
pagination.currentPageIndexProperty().addListener((obs, oldIndex, newIndex) -> {
			System.out.println(newIndex);
});
```

## TreeView

```java
TreeItem<Person> root = new TreeItem<>(new Person("Sales Team", ""));
root.setExpanded(true);
for (Person p : personList) {
	TreeItem<Person> item = new TreeItem<>(p);
	root.getChildren().add(item);
}
treeView.setRoot(root);
```

## TreeTableView

## Dropdown

Use ComboBox of type String.

```java
data = FXCollections.observableArrayList(stringArraylist);
list.setItems(data);
```

## Spinner

### Number

```java
SpinnerValueFactory<Integer> numberFactory = new SpinnerValueFactory.IntegerSpinnerValueFactory(1, 5, 3);
numberFactory.valueProperty().addListener((obs, oldVal, newVal) -> {
	// onChangeHandler
	numberValue.setText(newVal.toString());
});
numberSpinner.setValueFactory(numberFactory);
```

### String

```java
SpinnerValueFactory<String> textFactory = new SpinnerValueFactory.ListSpinnerValueFactory<String>(list);
textFactory.setValue("Mai");
textFactory.valueProperty().addListener((obs, oldVal, newVal) -> {
	// onChangeHandler
	textValue.setText(newVal.toString());
});
textSpinner.setValueFactory(textFactory);
```

## Canvas

Stroke is just outline and fill which fills it in.

```java
GraphicsContext gc = canvas.getGraphicsContext2D();
gc.setFill(Color.GREEN);
gc.setStroke(Color.BLUE);
gc.setLineWidth(5);
gc.strokeLine(40, 10, 10, 40);
gc.fillOval(10, 60, 30, 30);
```

## Subscene

```java
@FXML
	public void initialize() {
		subscene00.setRoot(loadComponent(new Person("Bob", "Ross")));
		subscene10.setRoot(loadComponent(new Person("Gay", "Boy")));
		subscene01.setRoot(loadComponent(new Person("Mickey", "Mouse")));
		subscene11.setRoot(loadComponent(new Person("Mister", "Test")));
	}

	private Parent loadComponent(Person person) {
		Parent layout = null;
		try {
			FXMLLoader loader = new FXMLLoader();
			loader.setLocation(MainApp.class.getResource("view/Component.fxml"));
			// info can be passed via the controller constructor
			loader.setController(new ComponentController(person));

			layout = loader.load();
		} catch (IOException e) {
			e.printStackTrace();
		}
		return layout;
	}
```

## Diagram

### Pie Chart

Adds up to 100%.

```java
ObservableList<PieChart.Data> pieChartData =
                FXCollections.observableArrayList(
                new PieChart.Data("Grapefruit", 13),
                new PieChart.Data("Oranges", 25),
                new PieChart.Data("Plums", 10),
                new PieChart.Data("Pears", 22),
                new PieChart.Data("Apples", 30));
```

### Bar Chart

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e28d8599-b34f-4724-9925-367a4dfbb627/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e28d8599-b34f-4724-9925-367a4dfbb627/Untitled.png)

```java
final CategoryAxis xAxis = new CategoryAxis();
final NumberAxis yAxis = new NumberAxis();
final BarChart<String,Number> bc = new BarChart<String,Number>(xAxis,yAxis);
xAxis.setLabel("Country");       
yAxis.setLabel("Value");

XYChart.Series series1 = new XYChart.Series();
series1.setName("2003");       
series1.getData().add(new XYChart.Data(austria, 25601.34));
series1.getData().add(new XYChart.Data(brazil, 20148.82));
series1.getData().add(new XYChart.Data(france, 10000));
series1.getData().add(new XYChart.Data(italy, 35407.15));
series1.getData().add(new XYChart.Data(usa, 12000));      

XYChart.Series series2 = new XYChart.Series();
series2.setName("2004");
series2.getData().add(new XYChart.Data(austria, 57401.85));
series2.getData().add(new XYChart.Data(brazil, 41941.19));
series2.getData().add(new XYChart.Data(france, 45263.37));
series2.getData().add(new XYChart.Data(italy, 117320.16));
series2.getData().add(new XYChart.Data(usa, 14845.27));  

XYChart.Series series3 = new XYChart.Series();
series3.setName("2005");
series3.getData().add(new XYChart.Data(austria, 45000.65));
series3.getData().add(new XYChart.Data(brazil, 44835.76));
series3.getData().add(new XYChart.Data(france, 18722.18));
series3.getData().add(new XYChart.Data(italy, 17557.31));
series3.getData().add(new XYChart.Data(usa, 92633.68));

bc.getData().addAll(series1, series2, series3);
```

### Line Chart

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0b5099f6-49b6-4c22-9144-cc985a17513c/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0b5099f6-49b6-4c22-9144-cc985a17513c/Untitled.png)

```java
final NumberAxis xAxis = new NumberAxis();
final NumberAxis yAxis = new NumberAxis();
xAxis.setLabel("Number of Month");
final LineChart<Number,Number> lineChart = new LineChart<Number,Number>(xAxis,yAxis);
        
lineChart.setTitle("Stock Monitoring, 2010");
//defining a series
f
series.setName("My portfolio");
//populating the series with data
series.getData().add(new XYChart.Data(1, 23));
series.getData().add(new XYChart.Data(2, 14));
series.getData().add(new XYChart.Data(3, 15));
series.getData().add(new XYChart.Data(4, 24));
series.getData().add(new XYChart.Data(5, 34));
series.getData().add(new XYChart.Data(6, 36));
series.getData().add(new XYChart.Data(7, 22));
series.getData().add(new XYChart.Data(8, 45));
series.getData().add(new XYChart.Data(9, 43));
series.getData().add(new XYChart.Data(10, 17));
series.getData().add(new XYChart.Data(11, 29));
series.getData().add(new XYChart.Data(12, 25));

Scene scene  = new Scene(lineChart,800,600);
lineChart.getData().add(series);
```

## Set Image

File starts in project base.

```java
File imageFile = new File("res/logo.png");
Image logo = new Image(imageFile.toURI().toString());
logoImage.setImage(logo);
```

## Timeline

```java
Timeline timeline = new Timeline(
    new KeyFrame(Duration.seconds(3), e -> {
        // code to execute here...
    })
);
timeline.setCycleCount(Timeline.INDEFINITE); 
timeline.play();
timeline.stop();
```
