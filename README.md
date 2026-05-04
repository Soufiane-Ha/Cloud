# Cloud

~~~
import org.cloudbus.cloudsim.*;
import org.cloudbus.cloudsim.core.CloudSim;

import org.cloudbus.cloudsim.provisioners.BwProvisionerSimple;
import org.cloudbus.cloudsim.provisioners.PeProvisionerSimple;
import org.cloudbus.cloudsim.provisioners.RamProvisionerSimple;

import java.util.*;

public class Main {

    public static void main(String[] args) {

        System.out.println("Starting CloudSim...");

        try {

            int numUser = 1;
            Calendar calendar = Calendar.getInstance();
            boolean traceFlag = false;

            CloudSim.init(numUser, calendar, traceFlag);

            Datacenter datacenter0 = createDatacenter("Datacenter_0");

            DatacenterBroker broker = new DatacenterBroker("Broker");

            int brokerId = broker.getId();

            List<Vm> vmList = new ArrayList<>();

            for (int i = 0; i < 4; i++) {

                Vm vm = new Vm(
                        i,
                        brokerId,
                        1000,
                        1,
                        512,
                        1000,
                        10000,
                        "Xen",

                       // new CloudletSchedulerTimeShared()

                         new CloudletSchedulerSpaceShared()
                );

                vmList.add(vm);
            }

            broker.submitVmList(vmList);

            List<Cloudlet> cloudletList = new ArrayList<>();

            UtilizationModel utilizationModel = new UtilizationModelFull();

            for (int i = 0; i < 10; i++) {

                Cloudlet cloudlet = new Cloudlet(
                        i,
                        40000,
                        1,
                        300,
                        300,
                        utilizationModel,
                        utilizationModel,
                        utilizationModel
                );

                cloudlet.setUserId(brokerId);

                cloudletList.add(cloudlet);
            }

            broker.submitCloudletList(cloudletList);

            CloudSim.startSimulation();

            List<Cloudlet> newList = broker.getCloudletReceivedList();

            CloudSim.stopSimulation();

            System.out.println("Simulation Finished!");

            for (Cloudlet cloudlet : newList) {

                System.out.println(
                        "Cloudlet ID: " + cloudlet.getCloudletId()
                                + " | VM ID: " + cloudlet.getVmId()
                                + " | Start Time: " + cloudlet.getExecStartTime()
                                + " | Finish Time: " + cloudlet.getFinishTime()
                                + " | CPU Time: " + cloudlet.getActualCPUTime()
                );
            }

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private static Datacenter createDatacenter(String name) {

        List<Host> hostList = new ArrayList<>();

        List<Pe> peList = new ArrayList<>();

        peList.add(new Pe(0, new PeProvisionerSimple(1000)));

        int ram = 2048;
        long storage = 1000000;
        int bw = 10000;

        hostList.add(
                new Host(
                        0,
                        new RamProvisionerSimple(ram),
                        new BwProvisionerSimple(bw),
                        storage,
                        peList,
                        new VmSchedulerTimeShared(peList)
                )
        );

        String arch = "x86";
        String os = "Linux";
        String vmm = "Xen";

        DatacenterCharacteristics characteristics =
                new DatacenterCharacteristics(
                        arch,
                        os,
                        vmm,
                        hostList,
                        10.0,
                        3.0,
                        0.05,
                        0.1,
                        0.1
                );

        Datacenter datacenter = null;

        try {
            datacenter = new Datacenter(
                    name,
                    characteristics,
                    new VmAllocationPolicySimple(hostList),
                    new LinkedList<>(),
                    0
            );
        } catch (Exception e) {
            e.printStackTrace();
        }

        return datacenter;
    }
}
~~~
