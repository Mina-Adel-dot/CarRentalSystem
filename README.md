[README.md](https://github.com/user-attachments/files/27984718/README.md)
# 🚗 Car Rental System — WPF MVVM Desktop Application

> A clean, beginner-friendly **Windows desktop application** built with **WPF + C# + MVVM architecture**  
> University Visual Programming Project · .NET 9 · Windows Presentation Foundation

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [Architecture — MVVM Pattern](#-architecture--mvvm-pattern)
- [Project Structure](#-project-structure)
- [Requirements Checklist](#-requirements-checklist)
- [How to Run](#-how-to-run)
- [File-by-File Explanation](#-file-by-file-explanation)
- [Key WPF Concepts Used](#-key-wpf-concepts-used)
- [Defense Q&A Summary](#-defense-qa-summary)

---

## 🔍 Overview

**Car Rental System** is a small-town digital rental agency application that allows staff to:

- Browse the full vehicle fleet in a searchable, filterable table
- Select an available car and open a rental checkout form
- Pick start and end dates — the total price is **calculated automatically**
- Confirm the booking (the car is then marked as unavailable)

The project is designed to demonstrate all core **WPF + MVVM** concepts in the most beginner-friendly way possible, with every file and line thoroughly commented.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🚗 Fleet View | DataGrid listing all cars with type, daily rate, and availability |
| 🔍 Live Search | Real-time search/filter by car name or type |
| ⏳ Async Loading | Simulated database load with a loading spinner |
| 🛒 Checkout Form | Second window with car details, date pickers, and price summary |
| 💰 Auto Price Calc | Total price updates instantly as dates change |
| ✅ Validation | Date validation (past dates, end before start, max 30 days) |
| 🔒 Smart Button | Checkout button auto-disables when no car selected or car unavailable |
| 🎨 Consistent UI | Global styles in `App.xaml` — no repeated styling |

---

## 🖼 Screenshots

### Fleet View (Main Window)
```
┌──────────────────────────────────────────────────────┐
│  🚗  Car Rental System   Select a car and checkout   │  ← Dark header
├──────────────────────────────────────────────────────┤
│  🔍  Search by name or type…                         │  ← Live filter
├──────────────────────────────────────────────────────┤
│  Car Name        │ Type     │ Daily Rate │ Available  │
│──────────────────┼──────────┼────────────┼────────────│
│  Toyota Corolla  │ Sedan    │ $50.00     │    ☑      │
│  Hyundai Tucson  │ SUV      │ $80.00     │    ☑      │
│  Ford Mustang    │ Sports   │ $120.00    │    ☐      │  ← Unavailable
│  ...             │ ...      │ ...        │    ...     │
├──────────────────────────────────────────────────────┤
│  6 cars loaded. Select one and click Checkout.       │
│                          [ 🛒  Checkout Selected Car ]│
└──────────────────────────────────────────────────────┘
```

### Checkout Window (Second View)
```
┌──────────────────────────────────────┐
│  🛒  Rental Checkout                 │
├──────────────────────────────────────┤
│  Selected Car                        │
│  Toyota Corolla                      │
│  Sedan  •  Daily Rate: $50.00        │
├──────────────────────────────────────┤
│  Rental Period                       │
│  Start Date  [ 20/05/2026 ▼ ]        │
│  End Date    [ 25/05/2026 ▼ ]        │
├──────────────────────────────────────┤
│  Price Summary                       │
│  Number of Days          5 day(s)    │
│  ─────────────────────────────────── │
│  Total Price             $250.00     │
├──────────────────────────────────────┤
│             [ Cancel ] [ ✔ Confirm ] │
└──────────────────────────────────────┘
```

---

## 🏗 Architecture — MVVM Pattern

```
┌─────────────────────────────────────────────────────────────┐
│                        MVVM Pattern                         │
│                                                             │
│   ┌──────────┐   Data Binding   ┌──────────────────────┐   │
│   │          │ ←────────────── │                      │   │
│   │   VIEW   │                  │    VIEW MODEL        │   │
│   │  (XAML)  │ ───Commands────► │  (C# Logic + State)  │   │
│   │          │                  │                      │   │
│   └──────────┘                  └──────────┬───────────┘   │
│                                            │               │
│                                     reads/writes           │
│                                            │               │
│                                  ┌─────────▼──────────┐   │
│                                  │       MODEL        │   │
│                                  │   (Plain C# Data)  │   │
│                                  └────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

| Layer | Files | Responsibility |
|-------|-------|----------------|
| **Model** | `Car.cs`, `Rental.cs` | Raw data — zero UI knowledge |
| **ViewModel** | `FleetViewModel.cs`, `CheckoutViewModel.cs`, `BaseViewModel.cs` | Business logic, commands, state |
| **View** | `MainWindow.xaml`, `CheckoutWindow.xaml` | Display only — zero logic |
| **Commands** | `RelayCommand.cs` | ICommand bridge between View and ViewModel |
| **Data** | `CarRepository.cs` | In-memory data source (simulates a database) |

---

## 📁 Project Structure

```
d:\CarRentalSystem\
│
├── CarRentalSystem.sln          ← Open this in Visual Studio
├── CarRentalSystem.csproj       ← Project configuration file
│
├── App.xaml                     ← App entry point + global styles/resources
├── App.xaml.cs                  ← App code-behind (minimal)
│
├── MainWindow.xaml              ← Fleet View (Window 1)
├── MainWindow.xaml.cs           ← Fleet View code-behind (minimal)
│
├── Models\
│   ├── Car.cs                   ← Car data class (Model)
│   └── Rental.cs                ← Rental transaction class (Model)
│
├── Data\
│   └── CarRepository.cs         ← In-memory "fake database"
│
├── Commands\
│   └── RelayCommand.cs          ← ICommand implementation
│
├── ViewModels\
│   ├── BaseViewModel.cs         ← INotifyPropertyChanged base
│   ├── FleetViewModel.cs        ← Logic for MainWindow
│   └── CheckoutViewModel.cs     ← Logic for CheckoutWindow
│
└── Views\
    ├── CheckoutWindow.xaml      ← Checkout Form (Window 2)
    └── CheckoutWindow.xaml.cs   ← Checkout code-behind (minimal)
```

---

## ✅ Requirements Checklist

| University Requirement | Implemented | Where |
|------------------------|:-----------:|-------|
| WPF with C# | ✅ | All `.xaml` + `.cs` files |
| MVVM Architecture | ✅ | `ViewModels/` folder |
| At least TWO Views/Windows | ✅ | `MainWindow.xaml` + `CheckoutWindow.xaml` |
| Data Binding (extensive) | ✅ | Every `{Binding ...}` in XAML |
| `INotifyPropertyChanged` | ✅ | `BaseViewModel.cs` → inherited by all VMs |
| `ObservableCollection<T>` | ✅ | `FleetViewModel.Cars` |
| `ICommand` | ✅ | `RelayCommand.cs` + 3 commands wired in VMs |
| Rental cost calculation | ✅ | `CheckoutViewModel.TotalPrice` |
| `DailyRate × Days` formula | ✅ | `TotalPrice = RentalDays * Car.DailyRate` |
| Start/End Date selection | ✅ | `DatePicker` controls in `CheckoutWindow.xaml` |
| Beginner-friendly code | ✅ | All files fully commented line by line |

---

## 🚀 How to Run

### Prerequisites
- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- Windows OS (WPF is Windows-only)
- Visual Studio 2022 **or** any terminal

### Option A — Visual Studio (Recommended)
1. Double-click `CarRentalSystem.sln`
2. Press **F5** (or the ▶ Run button)

### Option B — Command Line
```powershell
cd d:\CarRentalSystem
dotnet run --project CarRentalSystem.csproj
```

### Option C — Build Only (verify no errors)
```powershell
dotnet build CarRentalSystem.csproj
# Expected: Build succeeded. 0 Warning(s). 0 Error(s).
```

---

## 📖 File-by-File Explanation

### `CarRentalSystem.csproj` — Project Configuration

```xml
<Project Sdk="Microsoft.NET.Sdk">
```
Every .NET project starts with `<Project Sdk="...">`. The SDK provides all the build rules automatically.

```xml
  <OutputType>WinExe</OutputType>
```
`WinExe` = a Windows desktop app. It will not show a console window (that would be `Exe`).

```xml
  <TargetFramework>net9.0-windows</TargetFramework>
```
Targets .NET 9 on Windows. The `-windows` suffix enables WPF and other Windows-specific APIs.

```xml
  <UseWPF>true</UseWPF>
```
This single line activates the entire WPF framework — without it, XAML files would not compile.

---

### `App.xaml` — Application Entry Point & Global Styles

```xml
<Application x:Class="CarRentalSystem.App"
             StartupUri="MainWindow.xaml">
```
- `x:Class` links this XAML to the `App` class in `App.xaml.cs`
- `StartupUri` tells WPF which window to show first when the app starts

```xml
<BooleanToVisibilityConverter x:Key="BoolToVis"/>
```
A built-in WPF converter. Converts `true` → `Visible` and `false` → `Collapsed`.  
Used to show/hide the loading spinner and the error message panel.

```xml
<Style TargetType="Button">
```
A style without `x:Key` is an **implicit style** — it applies automatically to every `Button` in the app.  
This is why all buttons look blue and rounded without repeating the style in every XAML file.

---

### `Models/Car.cs` — The Car Data Model

**MVVM Role:** Model (M) — stores data, knows nothing about the UI.

```csharp
public class Car
{
    public string Name { get; set; }        // e.g. "Toyota Corolla"
    public string Type { get; set; }        // e.g. "Sedan", "SUV"
    public decimal DailyRate { get; set; }  // e.g. 50.00
    public bool IsAvailable { get; set; }   // true = free to rent
    public string Description { get; set; } // short info text
}
```
A plain C# class with **auto-properties** (`{ get; set; }`). No WPF references, no UI code.  
The `Car` model is the real-world object — just data.

---

### `Models/Rental.cs` — The Rental Transaction Model

```csharp
public class Rental
{
    public Car Car { get; set; }             // which car was rented
    public string CustomerName { get; set; } // who rented it
    public DateTime StartDate { get; set; }  // rental start
    public DateTime EndDate { get; set; }    // rental end

    // Computed property — no setter, calculated on the fly
    public int TotalDays => (EndDate - StartDate).Days;

    // Multiplies days by the car's price
    public decimal TotalPrice => TotalDays * (Car?.DailyRate ?? 0m);

    public string TotalPriceFormatted => TotalPrice.ToString("C2"); // "$250.00"
}
```
`=>` is a C# **expression body** — a compact way to write a property that just returns a calculation.  
`?.` is the **null-conditional operator** — if `Car` is null, return `0` instead of crashing.

---

### `Data/CarRepository.cs` — The Fake Database

**MVVM Role:** Data layer — between Model and ViewModel.

```csharp
public static class CarRepository
{
    public static List<Car> GetCars()
    {
        return new List<Car>
        {
            new Car { Name = "Toyota Corolla", Type = "Sedan", DailyRate = 50m, IsAvailable = true, ... },
            new Car { Name = "Ford Mustang",   Type = "Sports", DailyRate = 120m, IsAvailable = false, ... },
            // ...6 cars total
        };
    }
}
```
`static` means we never create an object — we just call `CarRepository.GetCars()` directly.  
`50m` — the `m` suffix tells C# this is a `decimal` literal (not `double`), which is important for money.  
In a real app this would query a SQL database; here it returns hard-coded data so nothing needs to be installed.

---

### `Commands/RelayCommand.cs` — ICommand Implementation

**MVVM Role:** The bridge between a button click and a ViewModel method.

```csharp
public class RelayCommand : ICommand
```
`ICommand` is a WPF interface with 3 members:

| Member | Purpose |
|--------|---------|
| `bool CanExecute(object)` | Should the button be enabled right now? |
| `void Execute(object)` | What happens when the button is clicked? |
| `event CanExecuteChanged` | Tell WPF to re-check `CanExecute` |

```csharp
private readonly Action<object> _execute;        // the method to run
private readonly Func<object, bool> _canExecute; // enable/disable logic
```

```csharp
public bool CanExecute(object parameter)
    => _canExecute == null || _canExecute(parameter);
```
If no `canExecute` function was given, always return `true` (always enabled).

```csharp
public event EventHandler CanExecuteChanged
{
    add    { CommandManager.RequerySuggested += value; }
    remove { CommandManager.RequerySuggested -= value; }
}
```
By hooking into WPF's `CommandManager`, the button state refreshes automatically whenever any UI input changes — no extra code needed.

---

### `ViewModels/BaseViewModel.cs` — INotifyPropertyChanged Base

**MVVM Role:** Foundation that all ViewModels inherit.

```csharp
public abstract class BaseViewModel : INotifyPropertyChanged
```
`abstract` = this class cannot be used directly. It only exists to be inherited.  
`INotifyPropertyChanged` = the WPF interface that enables data binding to update the UI automatically.

```csharp
public event PropertyChangedEventHandler PropertyChanged;
```
WPF subscribes to this event. When we raise it, WPF reads the property and refreshes the bound UI element.

```csharp
protected bool SetProperty<T>(ref T backingField, T value,
    [CallerMemberName] string propertyName = null)
{
    if (EqualityComparer<T>.Default.Equals(backingField, value))
        return false;        // value didn't change — skip

    backingField = value;    // update the stored value
    OnPropertyChanged(propertyName); // fire the event
    return true;
}
```
`ref backingField` — passes the private field **by reference** so we can change it here.  
`[CallerMemberName]` — C# automatically fills in the property name as a string so we never type it manually.

---

### `ViewModels/FleetViewModel.cs` — Brain of the Fleet View

```csharp
public ObservableCollection<Car> Cars { get; set; }
```
`ObservableCollection<T>` is like a `List<T>` but smarter — when you `Add()` or `Remove()` an item, the `DataGrid` refreshes **automatically** without extra code.

```csharp
public Car SelectedCar
{
    get => _selectedCar;
    set
    {
        SetProperty(ref _selectedCar, value);
        CommandManager.InvalidateRequerySuggested(); // re-check button state
    }
}
```
When the user clicks a row, `SelectedCar` updates. `InvalidateRequerySuggested()` immediately asks WPF to re-evaluate `CanExecute` on all commands, enabling/disabling the Checkout button automatically.

```csharp
public string SearchText
{
    get => _searchText;
    set
    {
        SetProperty(ref _searchText, value);
        ApplyFilter(); // re-filter every keystroke
    }
}
```
Every time the user types a character, `SearchText` updates and `ApplyFilter()` runs.

```csharp
CheckoutCommand = new RelayCommand(
    execute:    _ => OpenCheckout(),
    canExecute: _ => SelectedCar != null && SelectedCar.IsAvailable
);
```
The checkout button is only enabled when a car is selected **and** that car is available.

```csharp
private async Task LoadCarsAsync()
{
    IsLoading = true;
    await Task.Delay(1200); // simulates a database call
    Cars = new ObservableCollection<Car>(CarRepository.GetCars());
    IsLoading = false;
}
```
`async`/`await` keeps the UI responsive. The window appears instantly, then after 1.2 seconds the cars load and the spinner disappears.

---

### `ViewModels/CheckoutViewModel.cs` — Brain of the Checkout Form

```csharp
public DateTime? StartDate
{
    get => _startDate;
    set
    {
        SetProperty(ref _startDate, value);
        Validate();
        OnPropertyChanged(nameof(TotalPrice));
        OnPropertyChanged(nameof(RentalDays));
        OnPropertyChanged(nameof(TotalPriceFormatted));
    }
}
```
`DateTime?` — the `?` means **nullable** (the user might not have picked a date yet).  
Whenever the date changes, we re-validate, then manually notify WPF to refresh the computed properties.

```csharp
public int RentalDays
{
    get
    {
        if (StartDate == null || EndDate == null) return 0;
        int days = (EndDate.Value - StartDate.Value).Days;
        return days > 0 ? days : 0;
    }
}

public decimal TotalPrice => RentalDays * (_car?.DailyRate ?? 0m);
public string TotalPriceFormatted => TotalPrice.ToString("C2"); // "C2" = currency, 2 decimals
```
These are **computed properties** — they have no setter and are recalculated every time WPF reads them.

```csharp
ConfirmCommand = new RelayCommand(
    execute:    async _ => await ConfirmRentalAsync(),
    canExecute: _ => !HasError && RentalDays > 0 && !IsProcessing
);
```
The Confirm button is disabled if there is a validation error, if days = 0, or if a save is in progress.

```csharp
private void CloseWindowWithResult(bool result)
{
    foreach (Window w in Application.Current.Windows)
    {
        if (w.DataContext == this)
        {
            w.DialogResult = result;
            w.Close();
        }
    }
}
```
Finds the window whose `DataContext` is this ViewModel and closes it, returning `true` (confirmed) or `false` (cancelled) to the caller in `FleetViewModel`.

---

### `MainWindow.xaml` — Fleet View (Window 1)

```xml
<DataGrid ItemsSource="{Binding Cars}"
          SelectedItem="{Binding SelectedCar, Mode=TwoWay}"
          AutoGenerateColumns="False"
          IsReadOnly="True">
```
- `ItemsSource="{Binding Cars}"` — the grid rows come from `FleetViewModel.Cars`
- `SelectedItem="{Binding SelectedCar, Mode=TwoWay}"` — clicking a row updates `SelectedCar`; setting it in code highlights the row
- `AutoGenerateColumns="False"` — we define columns manually for full control

```xml
<TextBox Text="{Binding SearchText,
                        Mode=TwoWay,
                        UpdateSourceTrigger=PropertyChanged}">
```
`UpdateSourceTrigger=PropertyChanged` fires the binding update on every keystroke (not just on Enter or focus-lost), making the search truly live.

```xml
<Button Command="{Binding CheckoutCommand}" Content="🛒 Checkout Selected Car"/>
```
`Command="{Binding CheckoutCommand}"` — WPF automatically calls `CanExecute()` and grays out the button when it returns `false`. No code-behind needed.

```xml
<Border Visibility="{Binding IsLoading, Converter={StaticResource BoolToVis}}">
```
When `IsLoading = true`, `BoolToVis` converts it to `Visibility.Visible`. When `false`, it becomes `Collapsed` (element takes no space).

---

### `Views/CheckoutWindow.xaml` — Checkout Form (Window 2)

```xml
<DatePicker SelectedDate="{Binding StartDate, Mode=TwoWay}"
            DisplayDateStart="{x:Static sys:DateTime.Today}"/>
```
`SelectedDate` is two-way bound to `CheckoutViewModel.StartDate`.  
`DisplayDateStart` prevents picking past dates in the calendar popup.

```xml
<TextBlock Text="{Binding RentalDays, StringFormat='{}{0} day(s)'}"/>
```
`StringFormat` formats the number with extra text. `{}` is an escape sequence needed when the format string starts with `{`.

```xml
<TextBlock Text="{Binding TotalPriceFormatted}" FontSize="20" Foreground="#2C7BE5"/>
```
Displays the pre-formatted price string like `"$250.00"` directly from the ViewModel.

```xml
<Border Visibility="{Binding HasError, Converter={StaticResource BoolToVis}}">
    <TextBlock Text="{Binding ValidationMessage}"/>
</Border>
```
The entire error panel appears/disappears based on `HasError`. The message inside updates live.

---

### `MainWindow.xaml.cs` and `CheckoutWindow.xaml.cs` — Code-Behind Files

```csharp
public MainWindow()
{
    InitializeComponent(); // builds the UI from XAML
    DataContext = new FleetViewModel(); // the only important line
}
```
`DataContext` is the most important concept in WPF data binding.  
Every `{Binding ...}` in `MainWindow.xaml` looks for its property on this object.  
That's the **entire purpose** of the code-behind in an MVVM app — set the DataContext and nothing else.

---

## 🎓 Key WPF Concepts Used

| Concept | What It Does | Where Used |
|---------|-------------|------------|
| `{Binding PropertyName}` | Connects UI element to a ViewModel property | Every XAML file |
| `INotifyPropertyChanged` | Tells WPF "this property changed, refresh the UI" | `BaseViewModel.cs` |
| `ObservableCollection<T>` | A list that auto-updates bound controls on Add/Remove | `FleetViewModel.Cars` |
| `ICommand` / `RelayCommand` | Connects button clicks to ViewModel methods | `RelayCommand.cs` |
| `DataContext` | The source object for all `{Binding}` expressions in a window | Code-behind files |
| `BooleanToVisibilityConverter` | Converts `bool` → `Visible`/`Collapsed` | Loading spinner, error panel |
| `StringFormat` | Formats values in bindings (e.g. currency, "day(s)") | `CheckoutWindow.xaml` |
| `Mode=TwoWay` | Binding that reads and writes in both directions | DatePickers, SearchBox |
| `UpdateSourceTrigger=PropertyChanged` | Updates ViewModel on every keystroke | Search TextBox |
| `CanExecute` | Enables/disables a button automatically | Checkout + Confirm buttons |
| `ShowDialog()` | Opens a window as a modal dialog; waits for it to close | `FleetViewModel.OpenCheckout()` |
| `async`/`await` | Runs code asynchronously without freezing the UI | Load cars, confirm rental |

---

## 💬 Defense Q&A Summary

**Q: What is MVVM?**  
A: Model-View-ViewModel. The View (XAML) only displays. The ViewModel holds logic. The Model holds data. They communicate via data binding — the View never calls ViewModel methods directly (except through Commands).

**Q: Why use `INotifyPropertyChanged`?**  
A: Without it, WPF has no way to know when a property value changes. By raising the `PropertyChanged` event in `SetProperty()`, we tell WPF "refresh every UI element bound to this property."

**Q: Why `ObservableCollection` instead of `List`?**  
A: `List<T>` doesn't notify WPF when items are added or removed. `ObservableCollection<T>` does — it raises collection-changed events that the `DataGrid` listens to and refreshes automatically.

**Q: What does `RelayCommand` do?**  
A: It implements `ICommand` so that XAML `Button.Command` can call a ViewModel method. `CanExecute()` controls the button's enabled state; `Execute()` runs the action. `CanExecuteChanged` hooks into WPF's `CommandManager` so state updates automatically.

**Q: Why is code-behind nearly empty?**  
A: In MVVM, the View should contain zero business logic. All logic lives in the ViewModel. The code-behind only calls `InitializeComponent()` (required by WPF) and sets `DataContext` (required for binding).

**Q: How does the price calculate automatically?**  
A: `TotalPrice` is a computed C# property: `RentalDays * Car.DailyRate`. The `RentalDays` property itself computes `(EndDate - StartDate).Days`. When either date changes, the setter manually calls `OnPropertyChanged(nameof(TotalPrice))`, which tells WPF to re-read and display the new value.

---

## 👨‍💻 Author

**University Visual Programming Project**  
Framework: WPF · Language: C# · Pattern: MVVM · Platform: .NET 9 Windows

---

*Built with ❤️ for learning WPF and MVVM architecture.*
