# Table of Contents

* [locators](#locators)
  * [Locators](#locators.Locators)
    * [Header](#locators.Locators.Header)
    * [Main](#locators.Locators.Main)
    * [Account](#locators.Locators.Account)
    * [Registration](#locators.Locators.Registration)
    * [Login](#locators.Locators.Login)
    * [PasswordRecovery](#locators.Locators.PasswordRecovery)
    * [Constructor](#locators.Locators.Constructor)
    * [Profile](#locators.Locators.Profile)

<a id="locators"></a>

# locators

Predefined project-specific reusable locators.

<a id="locators.Locators"></a>

## Locators Objects

```python
class Locators()
```

Predefined reusable locators.

<a id="locators.Locators.Header"></a>

## Header Objects

```python
class Header()
```

Locators at page header.

<a id="locators.Locators.Header.ANCHOR_CONSTRUCTOR"></a>

#### ANCHOR\_CONSTRUCTOR

Link leads to page that contains ingredient constructor.

<a id="locators.Locators.Main"></a>

## Main Objects

```python
class Main()
```

Locators of main page.

<a id="locators.Locators.Main.OVERLAY"></a>

#### OVERLAY

Overlay that is displayed on page loading to be completed.

<a id="locators.Locators.Main.ANCHOR_ACCOUNT"></a>

#### ANCHOR\_ACCOUNT

Link leads to account login page or already registered profile.

<a id="locators.Locators.Main.ANCHOR_LOGO"></a>

#### ANCHOR\_LOGO

Link leads to account login page or already registered profile.

<a id="locators.Locators.Main.BUTTON_LOGIN"></a>

#### BUTTON\_LOGIN

Button leads to account login.

<a id="locators.Locators.Account"></a>

## Account Objects

```python
class Account()
```

Locators of account page.

<a id="locators.Locators.Account.ANCHOR_REGISTER"></a>

#### ANCHOR\_REGISTER

Link leads to account registration form.

<a id="locators.Locators.Account.ANCHOR_RECOVER_PASSWORD"></a>

#### ANCHOR\_RECOVER\_PASSWORD

Link leads to password recovery.

<a id="locators.Locators.Registration"></a>

## Registration Objects

```python
class Registration()
```

<a id="locators.Locators.Registration.ANCHOR_REGISTER"></a>

#### ANCHOR\_REGISTER

Input field for real name of user.

<a id="locators.Locators.Registration.INPUT_EMAIL"></a>

#### INPUT\_EMAIL

Input field for email of user.

<a id="locators.Locators.Registration.INPUT_PASSWORD"></a>

#### INPUT\_PASSWORD

Input field for password of user.

<a id="locators.Locators.Registration.PARAGRAPH_PASSWORD_ERROR"></a>

#### PARAGRAPH\_PASSWORD\_ERROR

Caption for invalid password entered.

<a id="locators.Locators.Registration.BUTTON_REGISTER"></a>

#### BUTTON\_REGISTER

Button submits account registration form.

<a id="locators.Locators.Login"></a>

## Login Objects

```python
class Login()
```

Locators of login form page.

<a id="locators.Locators.Login.INPUT_EMAIL"></a>

#### INPUT\_EMAIL

Input field for email of user.

<a id="locators.Locators.Login.INPUT_PASSWORD"></a>

#### INPUT\_PASSWORD

Input field for password of user.

<a id="locators.Locators.Login.BUTTON_LOGIN"></a>

#### BUTTON\_LOGIN

Button submits account login form.

<a id="locators.Locators.PasswordRecovery"></a>

## PasswordRecovery Objects

```python
class PasswordRecovery()
```

Locators of password recovery page.

<a id="locators.Locators.PasswordRecovery.ANCHOR_LOGIN"></a>

#### ANCHOR\_LOGIN

Link leads to account login.

<a id="locators.Locators.Constructor"></a>

## Constructor Objects

```python
class Constructor()
```

Locators of ingredient constructor section.

<a id="locators.Locators.Constructor.CONTAINER_INGREDIENTS"></a>

#### CONTAINER\_INGREDIENTS

Contains ingredient list items.

<a id="locators.Locators.Constructor.get_span_ingredient_group"></a>

#### get\_span\_ingredient\_group

```python
@staticmethod
def get_span_ingredient_group(ingredient_group: str) -> Locator
```

Tab of ingredient group.

<a id="locators.Locators.Constructor.get_title_ingredient_group"></a>

#### get\_title\_ingredient\_group

```python
@staticmethod
def get_title_ingredient_group(ingredient_group: str) -> Locator
```

Title of ingredient group as scroll item.

<a id="locators.Locators.Profile"></a>

## Profile Objects

```python
class Profile()
```

Locators of authorized user profile page.

<a id="locators.Locators.Profile.BUTTON_LOGOUT"></a>

#### BUTTON\_LOGOUT

Button performs logout.

