include $(TOPDIR)/rules.mk
include ../qt5base/files/qt-common.mk

PKG_NAME:=qt5serialport
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://invent.kde.org/qt/qt/qtserialport.git
PKG_SOURCE_BRANCH_REF:=kde/5.15
PKG_SOURCE_DATE:=$(QTC_SOURCE_DATE)
PKG_SOURCE_VERSION:=ca1f2486527e7acf87d466062c035845f9774573
PKG_MIRROR_HASH:=7a3387b91967ffb2192e4e45b09fa02e44acb8a94fffa0f49a4d8327455209b1

PKG_VERSION:=$(QTC_VERSION).$(subst -,,$(PKG_SOURCE_DATE))~$(call version_abbrev,$(PKG_SOURCE_VERSION))
PKG_SYS_NAME:=$(PKG_NAME)-$(PKG_VERSION)

PKG_BUILD_DIR=$(BUILD_DIR)/$(PKG_SYS_NAME)
PKG_BUILD_PARALLEL:=1
PKG_INSTALL:=1
PKG_BUILD_DEPENDS:=qt5base

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/nls.mk
include ../qt5base/files/qmake.mk

define Package/qt5serialport
  SECTION:=libs
  CATEGORY:=Libraries
  SUBMENU:=Libraries
  TITLE:=Qt5SerialPort
  URL:=https://invent.kde.org/qt
  MAINTAINER:=inoremap <inoremap@middle.of.nowhere>
  DEPENDS:=+qt5base-core
endef

define Build/Prepare
	$(call Build/Prepare/Default)

	( cd $(PKG_BUILD_DIR) ; syncqt.pl -version $(QTC_VERSION) )
endef

define Build/InstallDev
	$(call Build/Install/HostFiles,$(1))
	$(call Build/Install/Headers,$(1))
	$(call Build/Install/Libs,$(1),*)
endef

define Package/qt5serialport/install
	$(call Build/Install/Libs,$(1),libQt5SerialPort)
endef

$(eval $(call BuildPackage,qt5serialport))
