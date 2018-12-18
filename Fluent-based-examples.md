* First extend from AbstractMultiThreadedTest to get access to test entry points 
* Then decorate with @RunWith using DefaultTestRunner (or or your test runner extending AbstractTestRunner to get the FailureNotifier stuff injected properly)

* For example like this (Thread.sleep(1000) is the measurable item here):

<code>
@RunWith(DefaultTestRunner.class)
public final class FluentBasedTestExample extends AbstractMultiThreadedTest {

    @Test
    public void invocationBased() throws Exception {
        test().setup(setup().invocations(100).invocationRange(1000).build())
                .executable(new Executable() {
                    @Override
                    public void execute() throws Exception {
                        Thread.sleep(1000);
                    }
                }).start();
    }

    @Test
    public void durationMultiThreadWithRangeDefinitions()
            throws Exception {
        test().setup(
                setup().duration(Duration.seconds(15)).threads(10)
                        .invocationRange(1000).throughputRange(30).build())
                .executable(new Executable() {

                    @Override
                    public void execute() throws Exception {
                        Thread.sleep(1000);
                    }
                }).start();
    }

    @Test
    public void customSummaryAppender() throws Exception {
        test().setup(
                setup().duration(Duration.seconds(15)).threads(10)
                        .invocationRange(1000).throughputRange(30)
                        .summaryAppender(new SummaryAppender() {
                            @Override
                            public void append(Summary<?> summary) {
                                summary.text("Here's something cool!")
                                        .endOfLine()
                                        .bold("And some bolded text")
                                        .endOfLine();
                            }
                        }).build()).executable(new Executable() {

            @Override
            public void execute() throws Exception {
                Thread.sleep(1000);
            }
        }).start();
    }

    @Test
    public void withPerformanceRequirements() throws Exception {
        test().setup(setup().threads(10).invocations(100).build())
                .requirements(
                        requirements().average(30).max(200).median(20).build())
                .executable(new Executable() {
                    @Override
                    public void execute() throws Exception {
                        Thread.sleep(20);
                    }
                }).start();
    }

    @Test
    public void turningOffInvocationGraph() throws Exception {
        test().noInvocationGraph()
                .setup(setup().duration(Duration.seconds(5)).threads(10)
                        .invocationRange(1000).throughputRange(30).build())
                .executable(new Executable() {

                    @Override
                    public void execute() throws Exception {
                        Thread.sleep(1000);
                    }
                }).start();
    }

    @Test
    public void withAllowedException() throws Exception {
        test().setup(
                setup().threads(10).invocations(100).throughputRange(50)
                        .build()).allow(MyException.class)
                .executable(new Executable() {
                    @Override
                    public void execute() throws Exception {
                        Thread.sleep(100);
                    }
                }).start();
    }

}
</code>
