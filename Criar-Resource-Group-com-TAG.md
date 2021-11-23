provider "azurerm" {
    features{
    }
}

resource "azurerm_subscription" "subscriptionlab" {
  alias             = "examplesub"
  subscription_name = "LAB Claranet"
  subscription_id   = "xxxxxxxxxxxxxxxxxxxxxxx"
}

resource "azurerm_resource_group" "grupo-recursos" {
    name = "rgerickbrterraform"
    location = "West Europe"
     tags = {
         OWNER = "Erick Hipolito"
    }
}