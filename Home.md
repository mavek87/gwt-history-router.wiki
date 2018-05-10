# Welcome to the gwt-history-router wiki!

### Usage

1. Import the module in your gwt.xml file:

`<inherits name="com.matteoveroni.gwthistoryrouter.GwtHistoryRouter" />`

2. Populate the PageRegistry with all your pages and create a new router in your app entry point

`public class EntrySecondoModulo implements EntryPoint {`

	`private static final String APP_URL = "http://localhost:8080/app/";`

	`@Override`
	`public void onModuleLoad() {`
		`populatePageRegister();`

		`Router router = new Router(APP_URL, PageRegister.getMainPage().getURLHash());`
		`router.listenUrlChanges();`
	`}`

	`private void populatePageRegister() {`
		`final FirstPage firstPage = new FirtsPage();`
		`final PageOne pageOne = new PageOne();`
		`final PageTwo pageTwo = new PageTwo();`
		`PageRegister.addPages(firstPage, pageOne, pageTwo);`
		`PageRegister.setMainPage(firstPage);`
	`}`
`}`