TOP=../..

include $(TOP)/configure/CONFIG

# -------------------------------
# Build an Diamond Support Module
# -------------------------------

LIBRARY_IOC += ThermoFHT6020A

# xxxRecord.h will be created from xxxRecord.dbd
#DBDINC += xxx.h

# xxxRecord.dbd will be installed into <top>/dbd
##DBD += FHT6020A.dbd
##ThermoFHT6020A_DBD += base.dbd

# The following are compiled and added to the support library
#xxx_SRCS += xxxCodeA.c
#xxx_SRCS += xxxCodeB.c

# We need to link against the EPICS Base libraries
##FHT6020A_LIBS += $(EPICS_BASE_IOC_LIBS)

# ------------------------
# Build an IOC Application
# ------------------------

##PROD_IOC = ThermoFHT6020A

# ThermoFHT6020A.dbd will be installed into <top>/dbd
DBD += ThermoFHT6020A.dbd
DBD += ThermoFHT6020ASupport.dbd

# ThermoFHT6020A.dbd will be created from these files
ThermoFHT6020A_DBD += base.dbd
# #ThermoFHT6020A_DBD += xxx.dbd

# ThermoFHT6020A_registerRecordDeviceDriver.cpp will be created
# ThermoFHT6020A.dbd
ThermoFHT6020A_SRCS += ThermoFHT6020A_registerRecordDeviceDriver.cpp

# These two lines are needed for non-vxWorks builds, such as Linux
##ThermoFHT6020A_SRCS_DEFAULT += ThermoFHT6020AMain.cpp
##ThermoFHT6020A_SRCS_vxWorks += -nil-

# Add locally compiled object code
#ThermoFHT6020A_SRCS +=

# The following adds object code from base/src/vxWorks
ThermoFHT6020A_OBJS_vxWorks += $(EPICS_BASE_BIN)/vxComLibrary

# This line says that this IOC Application depends on the
# xxx Support Module
#ThermoFHT6020A_LIBS += xxx

# We need to link this IOC Application against the EPICS Base libraries
FHT6020A_LIBS += $(EPICS_BASE_IOC_LIBS)

include $(TOP)/configure/RULES
